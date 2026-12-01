# SPEC: Hands-Free Voice settings drawer for Mic-Toggle

Status: draft for implementation
Target: `Extension-Mic-Toggle/` in this repository (a fork; upstream drift is accepted)
Checked against: SillyTavern 1.19.0 (`release`), SillyTavern/Extension-Speech-Recognition (`main`)

## 1. Summary

Add a settings block to SillyTavern's **Extensions drawer** that controls the Mic-Toggle
("hands-free voice sequencing") extension. Every hard-coded value that matters when tuning a
VAD-based STT → LLM → TTS voice loop becomes a user setting. Along the way the extension is
modernized into a proper ST module and its behaviour is extended in five ways:

1. TTS detection covers ST's TTS audio playback (ElevenLabs, XTTS, Kokoro, etc.), not only System TTS.
2. The mic cannot re-arm while the LLM is still generating a reply (generation lock).
3. Speech Recognition's conflicting settings are managed automatically while hands-free is on.
4. A new endpointing behaviour: a maximum utterance length.
5. The `Ctrl+Shift+H` hotkey is replaced by a `/handsfree` slash command.

The README is rewritten as part of the same work (§16).

The work edits Mic-Toggle directly. No companion extension and no public JS API.

## 2. Background: current behaviour

`Extension-Mic-Toggle/index.js` is a single IIFE with no exports and no use of ST APIs.

- **State:** one private boolean, persisted in `localStorage["handsfree_seq_enabled"]`, default off.
- **Controls:** an injected `HF:ON/OFF` pill next to `#microphone_button`, and a `Ctrl+Shift+H` hotkey.
- **TTS detection:** wraps `window.speechSynthesis.speak/cancel` only. ST's TTS extension plays
  every other provider through a single `<audio id="tts_audio">` element, which Mic-Toggle cannot
  see. With those providers the mic stays live while the AI speaks.
- **Mic control:** clicks `#microphone_button` (owned by the Speech Recognition extension) and
  reads its state from the `fa-microphone-slash` class / `title` text.
- **VAD:** a separate `getUserMedia` stream plus an `AnalyserNode`. RMS is polled; once speech has
  lasted long enough and silence follows, it clicks "end and transcribe".
- **Hard-coded values:** see §5. `DEBUG = true` ships enabled.

Relevant facts about ST (verified in source):

- `TTS_JOB_STARTED` / `TTS_AUDIO_READY` / `TTS_JOB_COMPLETE` fire around audio **generation and
  queueing**, not playback. `TTS_JOB_COMPLETE` can fire while audio is still playing. Playback
  start/end must therefore come from the `#tts_audio` element.
- ST sets `#tts_audio.src = '/sounds/silence.mp3'` to unlock autoplay. That is not speech and must be ignored.
- Speech Recognition stores `extension_settings.speech_recognition.messageMode`
  (`append` | `replace` | `auto_send`) and `.voiceActivationEnabled` (its own VAD). Toggling
  voice activation has side effects (rebinding the mic button, opening or closing streams) that
  only run through its UI change handlers (`#speech_recognition_voice_activation_enabled`,
  `#speech_recognition_message_mode`).

## 3. Goals and non-goals

### Goals
- G1. One place, the Extensions drawer, to turn hands-free on and off and tune it.
- G2. Every value that affects VAD, endpointing, TTS/STT sequencing or mic plumbing is configurable,
  applied live, and resettable.
- G3. Calibration aids, so the speech threshold can be set from evidence, not guesswork.
- G4. Correct half-duplex behaviour with any ST TTS provider.
- G5. Hands-free "just works" with Speech Recognition, without the user having to know which STT
  settings conflict.
- G6. Native ST look and behaviour: follows the theme, works on phones and with the keyboard, localizable.

### Non-goals (this spec)
- Wand-menu entry.
- Barge-in (speaking over TTS to interrupt it).
- Named presets / profiles (export/import covers sharing).
- Per-device settings (all settings follow the ST user account).
- Replacing Speech Recognition or its recording pipeline.

## 4. Architecture changes

### 4.1 Module layout

```
Extension-Mic-Toggle/
  manifest.json
  index.js        ES module, exports init()
  settings.html   drawer template (rendered with renderExtensionTemplateAsync)
  style.css       scoped styles (meter, status line)
```

`manifest.json`:
```json
{
    "display_name": "Mic Toggle (TTS/STT)",
    "loading_order": 100,
    "js": "index.js",
    "css": "style.css",
    "author": "Andy Glenn",
    "version": "2.0.0",
    "minimum_client_version": "1.17.0",
    "hooks": { "activate": "init" }
}
```
- `js` becomes a string (it is currently an array).
- Drop the non-standard `name` and `entrypoint` fields.
- `loading_order` must be greater than Speech Recognition's so that `#microphone_button` and STT's
  settings controls exist at init time or soon after. Keep the existing mic-button wait as a fallback (§4.4).

### 4.2 Rules
- Top-level code has no side effects. Everything starts in `export async function init()`.
- All ST access goes through `SillyTavern.getContext()`. No imports from ST internals.
- Namespace: settings key `handsfree`; DOM ids, classes and CSS prefixed `handsfree_`; slash
  command `/handsfree`; log prefix `[HandsFree]`.
- The existing `window.__st_nativeSpeak` / `__st_seq_installed_final` re-install guards stay.

### 4.3 Settings storage
- Settings live in `extension_settings.handsfree`. Defaults are merged per key with
  `structuredClone`, and saves go through `saveSettingsDebounced()`.
- **Migration (once):** if `localStorage["handsfree_seq_enabled"]` exists and
  `extension_settings.handsfree.enabled` is unset, copy the value, then remove the localStorage key.
- A `schemaVersion` field (start at `1`) allows later migrations.

### 4.4 Boot
1. `init()` loads settings, runs the migration, renders the drawer into `#extensions_settings2`,
   registers the slash command, installs the TTS hooks (§6) and subscribes to ST TTS events.
2. Mic-button-dependent setup (the observer, the pill) waits for `settings.advanced.micSelector`.
   It uses a `MutationObserver` on `document.body` with a polling fallback at
   `advanced.bootPollMs`, and gives up quietly after 60 s with a debug log.
3. If `enabled` is true at boot, apply STT auto-management (§7) once STT's controls exist.

## 5. Settings schema

All durations are in ms unless noted. "Live" means the setting takes effect on the next VAD tick
or event. "Restart" means it takes effect by quietly restarting the VAD stream if one is running (§9).

### 5.1 Main section

| Key | Default | Range / type | UI | Applies | Was |
|---|---|---|---|---|---|
| `enabled` | `false` | bool | checkbox "Enable hands-free voice" | live | `handsfree_seq_enabled` |
| `levelThreshold` | `0.028` | 0.001–0.300, step 0.001 | slider + number, plus meter (§8) | live | `LEVEL_THRESHOLD` |
| `minSpeechMs` | `350` | 50–3000, step 50 | slider + number | live | `MIN_SPEECH_MS` |
| `silenceMsToStop` | `1100` | 200–5000, step 50 | slider + number | live | `SILENCE_MS_TO_STOP` |
| `maxUtteranceMs` | `0` (off) | 0, or 5000–300000, step 1000 | slider + number, "0 = no limit" | live | new (§10) |
| `ttsGapGraceMs` | `2000` | 0–10000, step 100 | slider + number | live | `TTS_GAP_GRACE_MS` |
| `resumeCooldownMs` | `300` | 0–3000, step 50 | slider + number | live | `RESUME_COOLDOWN_MS` |
| `echoCancellation` | `true` | bool | checkbox | restart | `getUserMedia` constraint |
| `noiseSuppression` | `true` | bool | checkbox | restart | `getUserMedia` constraint |
| `autoGainControl` | `true` | bool | checkbox | restart | `getUserMedia` constraint |
| `showPill` | `true` | bool | checkbox "Show HF button next to mic" | live | injected pill |
| `manageStt` | `true` | bool | checkbox "Manage Speech Recognition settings while on" | live | new (§7) |

### 5.2 Advanced / Debug sub-section

| Key | Default | Range / type | UI | Applies | Was |
|---|---|---|---|---|---|
| `detect.speechSynthesis` | `true` | bool | checkbox | live | implicit |
| `detect.ttsAudioElement` | `true` | bool | checkbox | live | new (§6) |
| `detect.ttsEvents` | `true` | bool | checkbox | live | new (§6) |
| `detect.otherMedia` | `false` | bool | checkbox "Any other page audio/video" | live | new (§6) |
| `generationLock` | `true` | bool | checkbox "Keep mic off while the AI is generating" | live | new (§6.1) |
| `pollMs` | `50` | 10–500, step 10 | number | live (reschedules interval) | `POLL_MS` |
| `fftSize` | `1024` | select: 256, 512, 1024, 2048, 4096 | select | restart | `analyser.fftSize` |
| `calibrateSeconds` | `3` | 1–10 | number | next calibration | new (§8.2) |
| `calibrateMultiplier` | `2.5` | 1.2–6.0, step 0.1 | number | next calibration | new (§8.2) |
| `clickVerifyMs` | `120` | 30–1000, step 10 | number | live | `CLICK_VERIFY_MS` |
| `maxRetries` | `4` | 1–10 | number | live | `MAX_RETRIES` |
| `micSelector` | `#microphone_button` | CSS selector string | text | on change: re-attach observer | `MIC_SELECTOR` |
| `bootPollMs` | `200` | 50–2000 | number | next boot | boot `setInterval` |
| `debugLog` | `false` | bool | checkbox "Log to browser console" | live | `DEBUG = true` |

Notes:
- `debugLog` defaults to **false** (a behaviour change: the current build logs by default).
- Number inputs are validated and clamped on change. An invalid value reverts to the last good value.
- `micSelector` is validated with `document.querySelector` in a try/catch; an invalid selector
  shows a warning toast and is not saved.

## 6. TTS ("AI speaking") detection

A single `speaking` signal replaces the current `ttsCount` logic:

```
speaking = (detect.speechSynthesis && synthCount > 0)
        || (detect.ttsAudioElement && ttsAudioPlaying)
        || (detect.ttsEvents       && ttsJobsPending > 0)
        || (detect.otherMedia      && otherMediaPlaying > 0)
```

The rising edge of `speaking` replaces `ttsStart()`: disarm the mic and clear timers. The falling
edge replaces `ttsEnd()`: start the `ttsGapGraceMs` grace timer, then `resumeCooldownMs`, then arm
the mic if `speaking` is still false. Grace exists to bridge gaps between chunks and segments; any
rising edge during grace cancels it.

Sources:
- **speechSynthesis:** the existing wrapper on `speak` / `cancel`, unchanged in behaviour. It feeds `synthCount`.
- **ST TTS audio element:** attach listeners to `#tts_audio` (found by id; re-find on boot if absent).
  - `playing` sets `ttsAudioPlaying = true`.
  - `ended`, `pause`, `emptied`, `error` set it to `false`.
  - Ignore any event where `currentSrc` ends with `/sounds/silence.mp3`.
- **ST TTS events:** via `getContext().eventSource`.
  - `TTS_JOB_STARTED` increments `ttsJobsPending`; `TTS_JOB_COMPLETE` decrements it (floored at 0).
  - Purpose: keep the mic disarmed while audio for a reply is still being *generated*, before
    playback starts, and between chunks of streamed providers.
  - Safety: reset `ttsJobsPending` to 0 on `CHAT_CHANGED`, and after 60 s with no TTS event, in
    case a job errors without emitting `TTS_JOB_COMPLETE`.
  - Handlers return immediately. No awaits.
- **Other media (off by default):** a delegated capture-phase `play` / `pause` / `ended` listener
  on `document` for `audio, video` elements other than `#tts_audio`. Useful for third-party TTS
  extensions that use their own elements; risky because UI sounds and embedded media would also mute the mic.

Toggling a source off mid-playback recomputes `speaking` immediately.

### 6.1 Generation lock

Separate from `speaking`, a `generating` flag stops the mic from arming while the LLM is still
writing a reply. This matters with ST's "narrate while streaming" (`periodic_auto_generation`)
and "narrate by paragraphs" options: paragraph 1 can finish playing while paragraph 2 is still
being generated, and a gap longer than `ttsGapGraceMs` would otherwise re-arm the mic mid-reply.

- `GENERATION_STARTED (type, options, dryRun)` sets `generating = true`, **except** when
  `dryRun === true` (prompt-manager token counting) or `type === 'quiet'` (background generations
  by other extensions, e.g. summaries).
- `GENERATION_ENDED` and `GENERATION_STOPPED` set `generating = false`. `GENERATION_ENDED` fires
  on completion, error and stop, so it reliably releases the lock.
- Also cleared on `CHAT_CHANGED` and when hands-free is disabled.
- While `generating` is true, the gap-grace/cooldown chain still runs, but the final
  `enforceMic(true)` is skipped. When `generating` falls to false and `speaking` is false, the
  normal grace chain starts again from the beginning.
- If `generating` becomes true while the mic is armed (e.g. the user typed and sent a message),
  disarm the mic.
- Controlled by `generationLock` (default on). Handlers return immediately; no awaits.

**Known behaviour, unchanged by design:** if a reply produces no TTS at all (TTS disabled, or
"narrate quoted/dialogues only" skips everything), nothing re-arms the mic. The user clicks the
mic (or runs `/handsfree on`) to continue. This is documented in the README.

## 7. Speech Recognition auto-management

Applies when `manageStt` is true.

**On enable** (and on boot with `enabled` true):
1. If STT's controls are absent (STT not installed/enabled, or provider `None`), show a warning on
   the status line ("Speech Recognition not available") and stop. Hands-free stays enabled.
2. Snapshot `messageMode` and `voiceActivationEnabled` into
   `extension_settings.handsfree.sttSnapshot = { messageMode, voiceActivationEnabled, setMessageMode, setVoiceActivation }`
   (the `set*` fields record what we wrote). Save.
3. If `voiceActivationEnabled` is true, set `#speech_recognition_voice_activation_enabled` unchecked
   and trigger `change`.
4. If `messageMode !== 'auto_send'`, set `#speech_recognition_message_mode` to `auto_send` and trigger `change`.
5. Show one info toast listing what was changed. No toast if nothing changed.

**On disable:**
- For each field, restore the snapshot value **only if** the current value still equals what we set.
  If the user changed it by hand while hands-free was on, their choice wins.
- Restore through the same UI controls + `change`. Clear the snapshot and save.

The snapshot lives in settings, not memory, so a reload with hands-free on still restores correctly
later. If `manageStt` is switched off while hands-free is on, restore immediately as if disabling.

## 8. Calibration

### 8.1 Live level meter
- A horizontal bar showing current RMS on a 0–`max(0.15, levelThreshold × 2)` scale, with a marker
  at `levelThreshold`. The bar takes the accent colour (`--SmartThemeQuoteColor`) when above the
  threshold and `--SmartThemeEmColor` below.
- Updated with `requestAnimationFrame`, and only while the main drawer is open
  (`inline-drawer-toggle` event on our drawer) and the tab is visible.
- **Source:**
  - If the VAD stream is running, read its analyser. No extra stream.
  - Otherwise the meter shows a "Start meter" button. Clicking it opens a monitor stream with the
    current constraints. The stream closes when the drawer collapses, the button is clicked again,
    or after 60 s. The meter never prompts for mic permission on its own.

### 8.2 Auto-calibrate
- A button: "Calibrate (stay quiet)". It uses the running analyser or a temporary stream, and
  samples RMS every `pollMs` for `calibrateSeconds`.
- **Noise floor** = the 95th-percentile sample. **Suggested threshold** =
  `clamp(floor × calibrateMultiplier, 0.005, 0.3)`, rounded to 0.001.
- The result appears in a confirm popup ("Noise floor 0.011 → suggested threshold 0.028. Apply?"),
  and is applied only on OK.
- A loader with its own handle runs during sampling. Cancel aborts it and releases any temporary stream.
- Errors (permission denied, no device) show an error toast.

## 9. Applying changes live
- **Live keys:** read from `settings` on each VAD tick or event. Never cached in local constants.
- **`pollMs`:** clear and recreate the interval.
- **Restart keys** (`echoCancellation`, `noiseSuppression`, `autoGainControl`, `fftSize`): if a VAD
  or monitor stream is running, stop it and start a new one with the new values. The
  speech/silence timing state resets. Debounce restarts by 300 ms so slider-like toggling does not thrash.
- **`micSelector`:** disconnect the old `MutationObserver`, re-run mic-button-dependent setup
  (observer, pill) against the new selector.
- **`showPill`:** add or remove the pill. Its click and appearance stay as today, but the styles
  move to `style.css` using theme variables.

## 10. New endpointing behaviour: max utterance (`maxUtteranceMs`, 0 = off)
- Starts at the first detected speech start in a recording.
- When it expires, end and transcribe exactly as the silence endpoint does (one click), then reset
  the speech timing state.
- Shown in the status line as "Max length reached" for the following state.

## 11. Slash command

`/handsfree [on|off|toggle|status]`, default `status`.

- Registered with `SlashCommandParser.addCommandObject(SlashCommand.fromProps(...))`, with an
  `enumList` for autocomplete.
- **Returns** the resulting state as a string: `on` or `off`.
- `status` returns the full state name from §12.
- Unknown argument: throws `Error("Expected on, off, toggle or status")`.
- Works with Quick Replies, so a QR button can stand in for the removed hotkey.

**Removed:** the `Ctrl+Shift+H` keydown listener and the `__handsfree_hotkey_installed` global.

## 12. State machine and status readout

The status line at the top of the drawer shows one of the states below, plus any warning
(STT missing, mic permission denied, mic button not found).

| State | Condition |
|---|---|
| Off | `enabled` false |
| Waiting for mic button | enabled, mic button not found yet |
| Idle | enabled, not speaking, mic not recording, no timers |
| Listening | mic recording, no speech yet |
| Hearing speech | mic recording, speech started |
| AI speaking | `speaking` true |
| AI generating | `generating` true, `speaking` false |
| Grace wait | grace timer running |
| Re-arming | cooldown timer running or `enforceMic` retrying |
| Error | last `enforceMic` exhausted retries, or `getUserMedia` failed (message shown) |

- State changes are centralised in one `setState(name, detail?)` function. It updates the status
  line (text only, via `.text()`) and, when `debugLog` is on, logs the transition.
- The status line uses `aria-live="polite"`.

## 13. Drawer UI

Mounted in `#extensions_settings2`. It uses ST's exact `inline-drawer` markup, with **no** custom
toggle handler.

```
▼ Hands-Free Voice
  [x] Enable hands-free voice                       Status: Listening
  ── Speech detection ─────────────────────────────
  Level threshold      [====|=====] [0.028]  (i)
  [meter ███████▏      |        ]  [Start meter] [Calibrate (stay quiet)]
  Min speech           [slider] [350] ms
  Silence to stop      [slider] [1100] ms
  Max utterance        [slider] [0] ms (0 = no limit)
  ── TTS sequencing ───────────────────────────────
  Gap grace            [slider] [2000] ms
  Resume cooldown      [slider] [300] ms
  ── Microphone processing ────────────────────────
  [x] Echo cancellation  [x] Noise suppression  [x] Auto gain
  ── Integration ──────────────────────────────────
  [x] Manage Speech Recognition settings while on
  [x] Show HF button next to mic
  [Reset to defaults] [Export] [Import]
  ▶ Advanced / Debug   (nested inline-drawer)
      Detection sources: [x] System TTS [x] ST TTS audio [x] ST TTS events [ ] Other page media
      [x] Keep mic off while the AI is generating
      Poll interval [50]   FFT size [1024 ▾]
      Calibration seconds [3]   Calibration multiplier [2.5]
      Click verify [120]   Max retries [4]
      Mic button selector [#microphone_button]   Boot poll [200]
      [ ] Log to browser console
```

UI rules:
- **Controls:** sliders use `neo-range-slider` + `neo-range-input` with `data-for`; checkboxes use
  `checkbox_label`; inputs and selects use `text_pole`; buttons are `div.menu_button.menu_button_icon`
  with `fa-solid` icons; Reset uses `red_button`.
- **Tooltips:** every tunable has a `fa-circle-info` tooltip in one plain sentence, e.g.
  "How much silence ends your turn and sends it for transcription."
- **Colours and sizes:** colours come only from `--SmartTheme*` variables, sizes from
  `--mainFontSize` / `em`, transitions from `--animation-duration`. Every rule is scoped under
  `.handsfree_settings`. No `!important`.
- **Strings:** all user-visible strings get `data-i18n` (HTML) or `t\`\`` (JS).
- **Phones:** the layout must work at phone width. Slider rows wrap (`flexBasis48p`).
- **Reset to defaults:** `callGenericPopup(..., POPUP_TYPE.CONFIRM)`. Resets every key in §5
  **except** `enabled` and `manageStt`, refreshes the UI and applies live/restart rules.
- **Export:** a popup with a read-only textarea holding pretty-printed JSON of the §5 keys (not
  `enabled`, not `sttSnapshot`), with a Copy button (`navigator.clipboard`, falling back to
  select-all) and the `schemaVersion`.
- **Import:**
  - Opens `Popup.show.input` for pasted JSON, which is parsed in a try/catch.
  - Unknown keys are ignored, and each known key is type-checked and clamped.
  - A summary toast reports "N settings imported, M ignored".
  - Afterwards the import applies live/restart rules. A wrong `schemaVersion` gives a warning but
    the import proceeds.

## 14. Error handling and degradation
- **Mic permission denied** (`NotAllowedError`): enter state Error and show one error toast
  (`preventDuplicates`). Do not retry until the user re-enables or clicks the mic.
- **No `#tts_audio`** (TTS extension disabled): the audio-element source is inactive. There is no
  warning, because System TTS may be in use.
- **No STT:** see §7.1.
- **`enforceMic` exhausts retries:** state Error with "Could not toggle mic", plus a debug log.
- **Errors in handlers:** event handlers and the VAD tick never throw into ST; they catch and debug-log.
- **Disabling hands-free:** clears all timers, stops VAD and monitor streams, restores STT (§7),
  resets counters and sets state Off. Existing behaviour is preserved.

## 15. Acceptance criteria
1. A fresh install shows the drawer collapsed, with hands-free off and defaults as in §5. No
   console output when `debugLog` is off.
2. An existing user with `localStorage["handsfree_seq_enabled"] = "true"` boots with hands-free on,
   and the localStorage key is removed.
3. With ElevenLabs (or any `<audio>`-based provider) and auto_send: the mic stays off from
   `TTS_JOB_STARTED` until `ttsGapGraceMs + resumeCooldownMs` after the last chunk's `ended`, then arms.
4. With System TTS, the current behaviour is unchanged.
5. Silence `/sounds/silence.mp3` playback never changes `speaking`.
6. Enabling with STT voice activation on and mode `append`: both are changed and a toast lists
   them. Disabling restores both. If the user changed mode by hand in between, mode is not restored.
7. Moving any §5.1 slider during a live conversation affects the next turn without a reload.
   Toggling echo cancellation while listening restarts the stream within ~300 ms, with no error.
8. The meter tracks speech while the drawer is open. Calibrate in a quiet room suggests a value
   between 0.005 and 0.3, and Apply updates the slider.
9. `maxUtteranceMs = 10000`: continuous speech is transcribed at 10 s.
10. `/handsfree toggle` flips state and returns `on`/`off`. `/handsfree status` returns the state
    name. `Ctrl+Shift+H` does nothing.
11. Export → Reset → Import restores every exported value.
12. The drawer looks native under at least one light and one dark theme and at phone width, and
    is operable by keyboard.
13. With "narrate while streaming" on and a slow model, the mic does not arm between narrated
    paragraphs of one reply. It arms only after generation ends and the last audio finishes plus
    grace and cooldown. A dry run (editing the prompt manager) or a quiet generation never sets
    the lock.
14. The README covers install, the drawer, `/handsfree`, and the recommended TTS/STT setup, and
    its code fences render correctly.

## 16. Decisions (formerly open questions)

- **D1. Replies with no TTS (was Q1):** left stalled by design. Nothing re-arms the mic; the user
  clicks it or runs `/handsfree on`. Documented in the README. (§6.1)
- **D2. No-speech timeout (was Q2): dropped.** Speech Recognition has no cancel action: stopping
  a recording always sends the audio for transcription. STT skips *empty* transcripts, but
  Whisper-family models often hear silence as "Thank you." or "you.", which with `auto_send` would
  be posted as a user message. No safe way to discard it exists without changing STT.
- **D3. Generation lock (was Q3): adopted.** See §6.1.
- **D4. README (was Q4): in scope.** Rewrite `README.md` with the same implementation:
  - Fix the install section (broken code fences, missing step 2).
  - Document the drawer settings, calibration and `/handsfree`.
  - Recommended setup: Speech Recognition installed with a non-streaming provider; any ST TTS
    provider; mention that hands-free manages STT voice activation and message mode while on.
  - Known behaviour from D1.
  - Remove the "Works with Whisper (Extras) + System TTS" limitation line.

## 17. Future work
- No-speech timeout, if Speech Recognition ever gains a way to cancel a recording without
  transcribing it (see D2).
- Barge-in (stop TTS when the user speaks; needs echo cancellation and a separate threshold).
- Named presets (Quiet room / Noisy room / Headset).
- Wand-menu quick toggle.
- Per-device overrides for mic-specific tunables.
- Upstreaming the changes to the original Mic-Toggle author.
