# Design

## Context

See proposal.md for motivation and specs/ for required behavior. Constraints that shape the design:

- herdr-app mods are JavaScript on gpui-kit. They cannot open the microphone or keep a process attached
  to a pipe, but they can `exec` programs (30 s default, 10 min cap), read `focused()` (space, tab, pane,
  terminal, cwd), post `notify()` toasts, receive bound keys and palette entries through `nextCommand()`,
  and wait on `watchFolder(dir)` for file changes.
- herdr-app key bindings fire on press only; there is no key-release event, so hold-to-talk is not possible.
- herdr-core (`hc`) exposes a documented, append-only JSON-RPC API (protocol generation 1, `schema/` in
  herdr-core). `terminal.send` always presses Enter and `terminal.keys` only presses named keys. Raw input
  is possible only through a framed `terminal.attach` channel.
- Linux first. Desktop audio is PipeWire or PulseAudio, both of which offer an ALSA device.

## Goals / Non-Goals

**Goals:**
- One mod folder plus one self-contained binary; no daemon, no systemd unit, no edits to other programs'
  config.
- Recording starts instantly; the model loads while the person speaks, so only inference remains after stop.
- Nothing runs while idle.

**Non-Goals:**
- A general dictation tool outside herdr-app.
- GPU acceleration in the default build (offered as an optional build feature).
- Supporting herdr-core protocol generations other than 1.

## Decisions

### 1. Two parts: a JavaScript mod and a Rust helper with one process per dictation

The mod handles UI only. The helper `herdr-voice` is a CLI whose short commands (`start`, `stop`, `cancel`,
`status`, `retry`, `copy`, `config`, `models`, `version`) return JSON at once. `start` spawns a detached
**session process** that records, transcribes, inserts, publishes its state and exits.

- *Alternative: a long-running daemon or systemd user service* (the Theyisuskill approach). Rejected:
  install burden, a process that runs while idle, and lifecycle code to manage. Loading the model per
  dictation costs about 0.2–1.5 s, which is hidden by loading it while recording.
- *Alternative: do everything inside `exec` calls.* Rejected: `exec` waits for the program and is capped at
  10 minutes; a recording must outlive the call that started it.

### 2. State is published as files; the mod watches the folder

The session process writes `state.json` (state, `started_at`, limit, last outcome code; no transcript)
atomically into `$XDG_RUNTIME_DIR/herdr-voice/` (mode 0700). The mod awaits `watchFolder` on that folder and
re-reads it on change, so idle costs nothing. While recording, the mod ticks its own displayed clock once a
second from `started_at`, without running a process.

- *Alternative: poll `herdr-voice status` every second.* Rejected by the `dictation-ui` spec (no idle polling).

### 3. Control goes through a Unix socket owned by the session

The session process listens on `control.sock` in the runtime folder. `stop` and `cancel` connect and send one
command. A `flock` on `session.lock` enforces one session at a time. If the socket is gone but `state.json`
says active, `status` repairs the state to `error` (a crashed session). This avoids PID-reuse problems with
signals.

### 4. Audio capture with cpal, kept in memory

`cpal` (ALSA backend on Linux) records the default input device as mono f32. Audio is resampled to 16 kHz with
`rubato` when the device rate differs, and held in a `Vec<f32>` (5 minutes ≈ 19 MB). It is never written to
disk, which meets the privacy requirement without temp-file cleanup.

- *Alternative: shell out to `pw-record`/`arecord`.* Rejected: an extra dependency and temp files.

### 5. Whisper through whisper-rs (whisper.cpp)

`whisper-rs` links whisper.cpp statically. The vocabulary list becomes the decoder's initial prompt. CPU is the
default; Cargo features `vulkan` and `cuda` enable GPU builds. Silence is detected before inference by an
energy gate and afterwards by whisper's no-speech probability, so silent recordings insert nothing.

- *Alternative: faster-whisper (Python/CTranslate2).* Rejected: a Python runtime breaks the one-binary goal.

### 6. Models: a fixed, checksummed catalogue

The binary carries a catalogue of ggml Whisper models (name, size, URL on Hugging Face
`ggerganov/whisper.cpp`, SHA-256). `herdr-voice models install <name>` downloads over HTTPS (`ureq` +
`rustls`) to a `.partial` file, verifies it, then renames it into `$XDG_DATA_HOME/herdr-voice/models/`.
Setup is the only time the helper uses the network.

### 7. Insertion through `hc connect` and a framed attach

The session process spawns `hc connect` (which follows herdr-core's own endpoint rules and reaches remote
machines by address). It sends `hello {framed: true}`, reads the terminal's size with `terminal.get`, then
`terminal.attach {terminal, cols, rows, history: 0}` with the current size so the attach does not resize the
terminal. It checks the first paint for the latest bracketed-paste mode (`CSI ?2004h`/`l`), sends the
sanitised text as one DATA frame (wrapped in `ESC[200~ … ESC[201~` when enabled), confirms delivery with a
following RPC round trip, sends CLOSE and exits. It never sends FOCUS, RESIZE or a carriage return.

- *Alternative: `terminal.send`, `hc send`, or a `send:` key action.* Rejected: they submit, or type into
  whatever has focus.
- *Alternative: connecting to the core socket directly.* Deferred: `hc connect` already handles endpoints,
  remotes and future transports.
- We will ask herdr upstream for a `terminal.paste {terminal, text}` method that never submits. If it lands,
  it replaces the attach path behind the same interface.

### 8. The helper owns configuration

Settings live in `$XDG_CONFIG_HOME/herdr-voice/config.toml` (model, language, vocabulary, replacement rules,
recording limit). The helper is the only writer: the popup calls `herdr-voice config set --json '…'`, which
validates the values and writes the file atomically. The last result (`raw` and `text`, plus the target) is kept
in `last.json` (0600) in the runtime folder, so it disappears at logout.

### 9. Clipboard through the helper

Mods cannot write text to the clipboard, so `herdr-voice copy` does it with `arboard` (X11, and Wayland through
the data-control protocol). If no clipboard is reachable it says so, and the text stays available in the popup.

### 10. Versioned contract between mod and helper

`herdr-voice version --json` returns `{version, protocol}`. The mod declares the protocol it needs and shows
setup guidance when the helper is missing or too old. All helper output is JSON with `ok`, and on failure a
stable `error.code` and a human `error.message`.

### 11. Distribution: the binary carries the mod

The mod files are embedded in the binary. `herdr-voice install-mod` writes them to
`~/.config/herdr-app/mods/herdr-voice/`. It refuses to overwrite a folder it did not create, prints the
suggested key binding instead of editing `keys.json`, then runs `herdr-app check`. The repo also keeps
`mods/herdr-voice/`, `RECIPE.md` and `preview.png` for the herdr.dev/mods flow. Releases: GitHub Actions builds
Linux x86_64 and aarch64 binaries, plus a Nix flake that provides the package and a dev shell.

### Repository layout

```
mods/herdr-voice/   main.js, mod.json, keys.json (suggested binding)
src/                Rust helper (cli, session, audio, transcribe, models, insert, config, state)
tests/              integration tests (insertion against a real herdr-core)
flake.nix           dev shell and package
RECIPE.md, preview.png, README.md
```

## Risks / Trade-offs

- [The attach path is meant for viewers, not scripted input] → Attach with the terminal's current size and
  never send FOCUS or RESIZE. Integration-test against each herdr-core release. Push upstream for
  `terminal.paste`.
- [Attaching may briefly count as an active viewer for size ownership] → Attach at the current size so nothing
  changes. Verify with a second viewer in the integration test.
- [Wayland compositors without data-control (GNOME) break `copy`] → Report clearly, and keep the text visible
  in the popup. Revisit with a portal-based clipboard if it is a common problem.
- [Model load plus inference on CPU may feel slow for `small`/`medium`] → Default to `base`, load during
  recording, show model speed hints in setup, and offer GPU features.
- [ALSA default device differs from the desktop's chosen microphone] → Use the PipeWire/Pulse ALSA plugin
  default, which follows the desktop setting. Add a device setting if testing shows problems.
- [herdr-app mod API changes] → Pin the tested herdr-app version in the README. `herdr-app check` in CI against
  the generated `.d.ts`.

## Migration Plan

New project, no migration. Install: put the binary on PATH, run `herdr-voice models install base` and
`herdr-voice install-mod`, then add the key binding. Rollback: delete `~/.config/herdr-app/mods/herdr-voice/`,
the binary and `~/.local/share/herdr-voice/`.

## Open Questions

- Which default key to suggest (must be free in herdr-app's default `keys.json` and not a common terminal
  key). Pick it during the mod task by reading the shipped defaults.
- Whether whisper.cpp's Silero VAD beats the energy gate plus no-speech probability enough to justify the
  extra small model download. Measure during the transcription task.
