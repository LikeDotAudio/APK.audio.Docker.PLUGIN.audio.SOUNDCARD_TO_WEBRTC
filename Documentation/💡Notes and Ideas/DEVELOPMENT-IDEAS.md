# Development ideas in PLUGIN.SOUNDCARD_IN

← [Notes and Ideas](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

These are directions that the code and its history show. This page holds no to-do list. Roadmap items live only in the monorepo `roadmap.htm`.

## One link, two plugins

The 2026-10-30 audit made `signal`, `card_state` and `settings` one copy, used by both ends.

## The bus as signalling

The plugin adds no HTTP server. The bus that already exists carries SDP and ICE.

## A versioned wire form

`SIGNAL_VERSION` lets a later form arrive without a half read by an old build.

*Part of APK.audio. MIT Licence.*
