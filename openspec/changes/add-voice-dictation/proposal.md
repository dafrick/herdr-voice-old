# Proposal

## Why

Talking to coding agents is faster than typing long prompts, but herdr-app has no voice input. The only
herdr-app dictation mod (Theyisuskill/herdr-voice) depends on Voxtype, Python, systemd and Wayland tools,
polls every second, and rewrites other programs' config. We want dictation that installs as one mod
folder plus one binary, runs Whisper locally on Linux, and never submits for the user.

## What Changes

- New herdr-app mod `mods/herdr-voice/`: a status-bar control (dictate / stop / cancel, elapsed time),
  a key command and palette entries to toggle dictation, toasts for outcomes, and a popup with the
  last result and settings.
- New Rust helper `herdr-voice` that the mod runs: records the default microphone, transcribes it
  locally with a Whisper model, and inserts the text into the terminal where recording started.
- Text is inserted as a bracketed paste through herdr-core's documented API. It is never followed by
  Enter. If the target terminal is gone, the text is kept for copy or retry instead of being typed
  somewhere else.
- Model management: the helper downloads a chosen Whisper model once, verifies it, and works offline
  after that.
- Packaging as a shareable herdr mod (`RECIPE.md`, `preview.png`, `herdr-mod` topic) and release
  binaries for Linux x86_64 and aarch64.

Out of scope for this change: macOS and Windows builds, hold-to-talk (herdr-app key bindings have no
key-release event), streaming text while speaking, LLM rewriting of transcripts, voice commands that
drive herdr, and Herdr TUI.

## Capabilities

### New Capabilities

- `dictation-session`: one dictation from start to finish: starting, stopping, cancelling, the
  recording limit, the states a session moves through, and recovering the last result.
- `speech-transcription`: turning recorded speech into text on the user's machine: models, language,
  vocabulary hints and privacy guarantees.
- `terminal-insertion`: delivering text into the target terminal: target capture, no-submit
  guarantee, sanitising, and what happens when the target changed or disappeared.
- `dictation-ui`: what the person sees and uses in herdr-app: the status control, key and palette
  commands, notifications, the result and settings popup, and setup when the helper is missing.

### Modified Capabilities

None (new project).

## Impact

- New code: `mods/herdr-voice/` (JavaScript, gpui-kit) and a Rust crate for the helper.
- Depends on: herdr-app's mod API (`exec`, `focused()`, `notify()`, `watchFolder`, `nextCommand`),
  herdr-core's API over `hc connect` (protocol generation 1), Linux audio (ALSA, which PipeWire and
  PulseAudio provide), whisper.cpp through Rust bindings.
- Writes only to its own places: `~/.config/herdr-app/mods/herdr-voice/`, the helper's config and
  model folders, and a private runtime folder. It does not modify other programs' configuration.
