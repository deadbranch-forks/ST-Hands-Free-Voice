# Roadmap

## Problems and Solutions

The hands-free voice loop is built on top of three separate pieces: SillyTavern's TTS extension,
the Speech Recognition (STT) extension, and Mic-Toggle. Several current limitations come from how
those pieces fit together, not from bugs in any single one. The aim is to fix these systemically
over time rather than layering workarounds on top of them.

The evidence below comes from the source of Mic-Toggle (`Extension-Mic-Toggle/index.js`),
SillyTavern's TTS extension (`public/scripts/extensions/tts/index.js`, `release` branch) and
SillyTavern/Extension-Speech-Recognition (`index.js`, `main` branch).

### Problems

#### P1. Two separate microphone pipelines
STT records with its own `MediaRecorder` stream. Mic-Toggle opens a second `getUserMedia` stream
only to run voice activity detection (VAD). The audio that decides "the user stopped speaking" is
therefore not the audio that gets transcribed, and the two streams can be configured differently.

#### P2. Control by scraping and synthetic clicks
STT exposes no API for its recording state. Mic-Toggle reads that state from the mic icon's
`fa-microphone-slash` class and its `title` text, and changes it by clicking `#microphone_button`,
retrying up to four times until the icon matches. Any change to STT's markup or wording breaks this.

#### P3. No hook into transcripts
STT goes straight from `processAudio` to `processTranscript` to `sendMessageAsUser`. There is no
way to cancel a recording without transcribing it, or to inspect or discard a transcript before it
is sent. This is why a no-speech timeout was dropped from the spec: stopping a silent recording
sends it for transcription, and Whisper-family models can turn silence into text such as
"Thank you.", which `auto_send` would then post as a user message.

#### P4. TTS has no "playback finished" signal
`TTS_JOB_STARTED`, `TTS_AUDIO_READY` and `TTS_JOB_COMPLETE` fire around audio generation and
queueing, not playback. `TTS_JOB_COMPLETE` can fire while audio is still playing. Anything that
needs to know "the AI stopped talking" has to watch the `#tts_audio` DOM element directly, and has
to ignore the `/sounds/silence.mp3` clip ST plays to unlock autoplay.

#### P5. No owner of conversational turn-taking
STT, TTS and Mic-Toggle each hold part of the turn state (recording, speaking, generating), and
Mic-Toggle reconstructs the rest by inference. STT also has its own VAD ("voice activation") that
competes with Mic-Toggle's for control of the same mic button.

### Solutions

#### S1. Document the structural limitations in the spec
Add a "Structural limitations" section to `SPEC.md` listing P1–P5. Each remaining workaround in
the spec is then labelled as temporary and linked to the problem it compensates for. A future
systemic redesign starts from this map instead of rediscovering it.

Addresses: P1–P5 (documentation; no behaviour change).

#### S2. Reconsider STT auto-management (SPEC §7)
SPEC §7 has Mic-Toggle change STT's voice-activation and message-mode settings by driving STT's
UI controls, snapshot the previous values, and restore them conditionally. This is a workaround
layered on P2 and P5 that a later redesign would have to remove. Options:

- Keep §7 as specified.
- Replace it with a warning line in the settings drawer when STT's settings conflict, plus setup
  instructions in the README.
- Remove it and rely on the README alone.

Addresses: P2, P5 (avoids adding to them).

Status: open, decision pending.
