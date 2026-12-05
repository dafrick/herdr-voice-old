# Tasks

## 1. Scaffolding

- [ ] 1.1 Add `flake.nix` with a dev shell (Rust stable, cmake, clang, pkg-config, alsa-lib, herdr-core `hc`) and verify `nix develop -c cargo --version` works
- [ ] 1.2 Create the Cargo crate `herdr-voice` with the module layout from design.md and a `version --json` command returning `{version, protocol: 1}`; verify `cargo run -- version --json` prints it
- [ ] 1.3 Add CI (GitHub Actions) running `cargo fmt --check`, `cargo clippy -D warnings` and `cargo test`; verify it passes on a push

## 2. Helper contract, config and state

- [ ] 2.1 Implement the JSON output envelope (`ok`, `error.code`, `error.message`) for every command; unit-test that failures never include transcript text
- [ ] 2.2 Implement `config get/set` with validation (vocabulary ≤100 terms of ≤80 chars, rule lengths, unique sources, limit range) and atomic writes to `config.toml`; unit-test validation and atomicity
- [ ] 2.3 Implement the private runtime folder (0700, owner check, no symlinks), atomic `state.json` writes and `last.json` (0600); unit-test permissions and rejection of an unsafe folder
- [ ] 2.4 Implement single-replacement-pass rules (case-insensitive, whole words, longest first, no cascade); unit-test the spec scenario `cloud code → Claude Code` with the cascading rule present
- [ ] 2.5 Document the CLI contract in `docs/helper-cli.md` and verify every documented command exists in `--help`

## 3. Models

- [ ] 3.1 Add the model catalogue (tiny/base/small/medium, `.en` variants, sizes, URLs, SHA-256) and `models list --json`; verify it lists sizes and the `base` default
- [ ] 3.2 Implement `models install <name>` (HTTPS download to `.partial`, progress lines, checksum, rename) and `models use/remove`; test checksum failure deletes the file using a local HTTP fixture
- [ ] 3.3 Verify with a real download of `tiny` that install, verification and selection work end to end

## 4. Recording and transcription

- [ ] 4.1 Implement cpal capture (default device, mono, resample to 16 kHz) into memory with start/stop; verify by a 3 s capture on a Linux desktop reporting non-zero RMS
- [ ] 4.2 Implement transcription with whisper-rs (selected model, language or auto, vocabulary as initial prompt); verify on bundled WAV fixtures (English, Spanish) that the expected words appear
- [ ] 4.3 Implement silence detection (energy gate plus no-speech probability); verify a silent fixture yields `no_speech` and a speech fixture does not
- [ ] 4.4 Add a `transcribe <wav>` debug command for fixtures only, and verify no command writes audio to disk (test the runtime folder after a session)

## 5. Terminal insertion

- [ ] 5.1 Implement the herdr-core client over `hc connect`: hello framed, frame codec, `terminal.get`, `terminal.attach` at the current size, CLOSE; unit-test the frame codec against the schema README layout
- [ ] 5.2 Implement bracketed-paste detection from the first paint, sanitising (drop controls except `\n`, `\t`), the 64 KiB limit and the single-line plain-input fallback; unit-test each rule including ESC from a replacement
- [ ] 5.3 Add a test program that enables or disables bracketed paste and records the bytes it receives; integration-test against a real `hc` that a paste arrives once, wrapped, with no CR/LF submit, and that the terminal size is unchanged
- [ ] 5.4 Integration-test target safety: an exited terminal keeps the text (`target_gone`), and focus elsewhere does not change the target

## 6. Dictation sessions

- [ ] 6.1 Implement `start --terminal <t>`: the lock, a detached session process, the control socket, model loading in parallel with recording, and the state `recording`; verify `state.json` shows `recording` within 500 ms
- [ ] 6.2 Implement `stop`, `cancel`, the recording limit with a 30 s warning, and the flow transcribing → inserting → idle; integration-test cancel during transcription inserts nothing
- [ ] 6.3 Implement crash repair in `status` (socket gone while active → `error`) and the microphone-unavailable error; test both
- [ ] 6.4 Implement `retry` (original terminal only) and `copy` / `copy --raw` with arboard, and `clear`; test that retry refuses a different terminal
- [ ] 6.5 Document session states and outcome codes in `docs/helper-cli.md`; verify against the implemented enum

## 7. herdr-app mod

- [ ] 7.1 Create `mods/herdr-voice/` (mod.json with palette entries, main.js status control reading `state.json` via `watchFolder`); verify `herdr-app check mods/herdr-voice` passes
- [ ] 7.2 Wire toggle/cancel through `nextCommand()` and the button, passing `focused().terminal` to `start`, and show "Focus a terminal to dictate" otherwise; verify by hand in herdr-app
- [ ] 7.3 Show the recording clock from `started_at` and outcome toasts with `notify()` (none on success); verify each outcome code maps to a message
- [ ] 7.4 Build the popup: last result actions, model and language pickers, vocabulary, rules, limit, save disabled while active; verify that saving changes the next dictation
- [ ] 7.5 Add helper detection (missing, too old, no model) with setup guidance; verify by removing the helper from PATH
- [ ] 7.6 Pick a free default key from herdr-app's shipped `keys.json`, put it in `mods/herdr-voice/keys.json` and document it; verify it does not clash with the defaults

## 8. Packaging and release

- [ ] 8.1 Embed the mod in the binary and implement `install-mod` (refuse to overwrite a foreign folder, print the key binding, run `herdr-app check`); test the refusal case
- [ ] 8.2 Add the Nix package output and a GitHub Actions release for Linux x86_64 and aarch64; verify that the release binaries run `version --json` on both architectures
- [ ] 8.3 Write `README.md` install and usage, `RECIPE.md` in herdr's recipe format, and capture `preview.png`; verify a fresh agent can follow the install section
- [ ] 8.4 File a herdr-core feature request for a non-submitting `terminal.paste` method, linking this project

## 9. Integration check

- [ ] 9.1 On a Linux desktop with herdr-app: fresh install from the release binary, dictate into Claude Code, Codex and a plain shell; confirm nothing is submitted, multi-line text stays one draft, and idle runs no processes

## Workflow follow-up

- Archive the change after the integration check passes and the repo is published with the `herdr-mod` topic.
