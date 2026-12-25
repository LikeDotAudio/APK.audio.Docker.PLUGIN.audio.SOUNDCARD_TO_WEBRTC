# PLUGIN.SOUNDCARD_IN contracts

← [Standards and Protocols](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

Every contract that this code keeps. The paths are under `SRC/`.

## Signalling (the Published Language, version 1)

One JSON object for each message, on `APK.audio/Audio/WebRTC/{room}/{offerer|answerer}`, QoS 1, not retained.

| Message | Direction |
|---|---|
| `{"v":1,"type":"hello"}` | answerer to offerer: say the offer again |
| `{"v":1,"type":"offer","sdp":"…"}` | offerer to answerer |
| `{"v":1,"type":"answer","sdp":"…"}` | answerer to offerer |
| `{"v":1,"type":"ice","candidate":"…"}` | either way |

A message with no `v` is version 1. A message with a greater `v` is ignored and logged.

Kept by `SRC/src/signal.rs:51`, `SRC/src/signal.rs:134`, `SRC/src/signal.rs:151`. The room is one topic segment.

## Audio

48 kHz, 2 channels, 20 ms Opus frames (`SRC/src/format.rs:10`).

## State topics (under `APK.audio/System/Protocols/soundcard_in/`)

| Topic | Retained | Payload | Kept by |
|---|---|---|---|
| `incoming/state` | yes | `listening`, `unavailable` | `SRC/src/card_state.rs:65` |
| `incoming/detail` | yes | why | `SRC/src/card_state.rs:65` |

## Command line and environment

| Name | Meaning | Kept by |
|---|---|---|
| `--list-devices` | print the input devices and exit | `SRC/src/main.rs:15` |
| `--device`, `APK_SOUNDCARD_DEVICE` | input device | `SRC/src/main.rs:84` |
| `--broker`, `--broker-port` | broker | `SRC/src/main.rs:29` |
| `--room`, `--stun` | room and ICE server | `SRC/src/main.rs:33` |

`APK_SOUNDCARD_ROOM` is a compose variable for `--room`.

## Configuration (`config.ini`, `[soundcard_in]`)

`raise` = `compose`, `room` = `default`, `stun` = `stun:stun.l.google.com:19302`, `device` (empty = host default). Arguments win over the environment and the file (`SRC/src/settings.rs:44`). The published config has the values in use (`SRC/src/settings.rs:67`).

## Exported modules

`signal`, `card_state` and `settings` are also the contract of `PLUGIN.SOUNDCARD_OUT`, which takes them from this crate.

## Shared runner contracts

The binary is built on `apk-plugin-runner` (the `APK.plugin.SDK` repository). The runner keeps these contracts for this module. The file paths are those of the monorepo engine tree.

| Contract | Value | Kept by |
|---|---|---|
| Broker | `MQTT_HOST`, `MQTT_PORT`, `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:338`, `DISCOVERY.Engine/SRC/RUNNER/src/session.rs:27` |
| Config, retained | `APK.audio/System/Protocols/soundcard_in/config` (`config.ini` as JSON), `/status` = `online`, `/host` on a broker that the bench owns | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:181` |
| Last will, retained | `APK.audio/System/Protocols/soundcard_in/incoming/state` = `unavailable` | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:36` |
| Tick | `APK.audio/System/Protocols/soundcard_in/incoming/telemetry` with `uptime_s`, `pid`, `last_tick_age_s` | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:68` |
| API description, retained | `APK.audio/System/Protocols/soundcard_in/incoming/api`; `APK.audio/System/Protocols/soundcard_in/outgoing/api_get` asks for it again | `DISCOVERY.Engine/SRC/RUNNER/src/api.rs:5` |
| Self test | `APK.audio/System/Protocols/soundcard_in/outgoing/selftest` and `/outgoing/selftest_run`; the result comes back in `incoming/` | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:337` |
| Config override | `APK_PLUGIN_CONFIG` = a `config.ini` file that replaces the compiled-in one | `DISCOVERY.Engine/SRC/RUNNER/src/group.rs:34` |
| Watchdog and stop | `APK_PLUGIN_STALL_SECS` (default 120), `APK_PLUGIN_DRAIN_SECS` (default 8), `APK_POD` | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:370` |
| Command line | no argument runs the agent; `--help` and `--version` print and exit | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:365` |
| Disable | `enabled = false`: the process idles and reports "disabled in config" | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:434` |
| Loopback telemetry | `GET /status` and `GET /telemetry` on `127.0.0.1:8216`; `APK_TELEMETRY_PORT` moves it, `0` turns it off | `agent.toml` `[telemetry]`, `DISCOVERY.Engine/SRC/RUNNER/src/loopback.rs:53` |

*Part of APK.audio. MIT Licence.*
