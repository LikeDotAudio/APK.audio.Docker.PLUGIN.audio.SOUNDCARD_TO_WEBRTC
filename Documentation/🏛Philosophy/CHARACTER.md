# The character of PLUGIN.SOUNDCARD_IN

← [Philosophy](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

## What it cares about

It cares that a missing card is a state that a person can read, not a restart loop.

## Its voice

"NO CARD IS A STATE, NOT A CRASH" (`SRC/src/main.rs:143`). The warning names what to do: "set APK_SOUNDCARD_DEVICE to one of" (`SRC/src/main.rs:165`).

## Odd choices, and the scars behind them

- **The crash loop of 2026-10-25.** Both sound plugins restarted every 60 seconds because the default card was the HDMI codec (`SRC/src/card_state.rs:5`).
- **The answerer asks.** A retained offer would be stale, so the receiver says `hello` (`SRC/src/signal.rs:15`).
- **Encoding has its own thread.** It must not run in the audio callback or on the async workers (`SRC/src/encode.rs:6`).
- **A dropped frame is a click; a blocked callback is an xrun** (`src/capture.rs`).

*Part of APK.audio. MIT Licence.*
