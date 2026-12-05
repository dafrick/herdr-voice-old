# herdr-voice

Local voice dictation for [Herdr App](https://github.com/herdrdev/herdr-app): press a key, speak, and the
text lands in the agent's input box in the pane you were in. It is never submitted for you.
Speech is transcribed on your machine with OpenAI's open Whisper models.

Status: planning. Specs and changes live in [`openspec/`](openspec/).

## Shape

- `mods/herdr-voice/`: the herdr-app mod (JavaScript, gpui-kit): status-bar control, popup, key commands.
- A small local helper the mod runs: records the microphone, runs Whisper, and pastes into the
  target terminal through herdr-core's API (bracketed paste, no Enter).

Shared as a herdr mod: a public repo with the mod folder, `RECIPE.md`, `preview.png` and the
GitHub topic `herdr-mod`, which lists it at herdr.dev/mods.
