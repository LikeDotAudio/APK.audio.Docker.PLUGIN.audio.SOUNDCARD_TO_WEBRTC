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

## Call rules

| Item | Contract | Kept by |
|---|---|---|
| Offer | published once; a `hello` before an answer publishes it again; a `hello` after an answer ends the call | `SRC/src/session.rs:120`, `:124` |
| Answer | only the first answer is applied | `SRC/src/session.rs:133` |
| Track | Opus, 48000 Hz, 2 channels, fmtp `minptime=10;useinbandfec=1`, track id `audio`, stream id `apk-soundcard` | `SRC/src/session.rs:48` |
| Liveness tick | 10 s | `SRC/src/session.rs:185` |
| Missing card | says `unavailable` with the usable names in `incoming/detail`, retries every 30 s | `SRC/src/main.rs:164`, `SRC/src/card_state.rs:27` |
| Device match | exact name, else a unique case-insensitive part | `SRC/src/devices.rs:44` |
| Input formats | F32, I16, U16; conformed to 48 kHz stereo | `SRC/src/capture.rs:41` |
| `APK_PLUGIN_CONFIG` | read by this binary; empty = compiled-in | `SRC/src/main.rs:77` |
| `--broker`, `--broker-port` | written into `MQTT_HOST`, `MQTT_PORT` | `SRC/src/main.rs:101` |
| Exit codes | 1 list failed, 2 bad room | `SRC/src/main.rs:67`, `:95` |
| `RUST_LOG` | tracing filter, `info` added | `SRC/src/main.rs:54` |

## Exported API

Crate `apkaudio_soundcard_to_webrtc` (`SRC/src/lib.rs`): modules `card_state`, `capture`, `devices`, `encode`, `format`, `session`, `settings`, `signal`, `self_test`, and `CONFIG_INI`. `signal` has `Signal`, `Role`, `encode`, `decode`, `topics_for`, `check_room`, `connect`, `loopback`, `Pacing`.

Compose runs `soundcard-to-webrtc --broker ${APK_BAREMETAL_MQTT_HOST} --broker-port ${APK_BAREMETAL_MQTT_PORT} --room ${APK_SOUNDCARD_ROOM}` with `/dev/snd` and group `audio` (`Docker/docker-compose.yml:39`).

## Container and build

| Item | Contract | Kept by |
|---|---|---|
| Compose | project `apk-audio`, service `soundcard-in`, container `Plugin-SOUNDCARD_IN`, profile `sound`, extends `plugin-host` | `Docker/docker-compose.yml` |
| Labels | `audio.apk.raise`, `audio.apk.serves`, `audio.apk.purpose` (with `.what`, `.why`) | `Docker/docker-compose.yml` |
| From `plugin-host` | host network, all capabilities dropped, read-only root, `/tmp` tmpfs, volumes `apk-audio-logs` on `/logs` and `apk-audio-mac-lookup-cache` on `/var/lib/apkaudio/mac`, healthcheck `apk-plugin-health` | `DISCOVERY.Engine/Docker/plugin-base.yml` |
| Environment from `plugin-host` | `MQTT_HOST` (from `APK_BAREMETAL_MQTT_HOST`, default `127.0.0.1`), `MQTT_PORT` (from `APK_BAREMETAL_MQTT_PORT`, default `1883`), `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD`, `APK_NODE`, `APK_IMAGE_REV` | `DISCOVERY.Engine/Docker/plugin-base.yml` |
| CI | reusable workflow `APK.plugin.SDK/.github/workflows/plugin-ci.yml@sdk-v2.5` | `.github/workflows/ci.yml` |

## Self-test checks

Names in the report, kept by `SRC/src/self_test.rs`: `landing_spots_build`, `config_section_still_names_this_module`, `the_default_room_is_one_topic_segment`, `a_bad_room_is_refused`, `the_frame_is_48k_stereo_20ms`, `48k_stereo_is_not_resampled`. The exported entry is `self_test_json(depth_word)`.

## Log lines and problem records (shared runner)

| Topic | Retained | Content | Kept by (engine tree) |
|---|---|---|---|
| `APK.audio/System/Log/soundcard_in/{level}` | no | contract `LogLine` | `DISCOVERY.Engine/SRC/RUNNER/src/report.rs:5`, `:273` |
| `APK.audio/System/Problems/soundcard_in/{key}` | yes, cleared when the fault ends | contract `ProblemRecord` | `DISCOVERY.Engine/SRC/RUNNER/src/report.rs:177`, `:185` |

## Audit coverage

Line-by-line contract audit. Blank lines, punctuation-only lines, comment lines, Rust `use` lines and `#[cfg(test)]` modules were filtered out before reading; their contents are not audited.

Read: `Docker/docker-compose.yml`, `.github/workflows/ci.yml`, `SRC/Cargo.toml`, `SRC/agent.toml`, `SRC/config.ini`, `SRC/src/capture.rs`, `card_state.rs`, `devices.rs`, `encode.rs`, `format.rs`, `lib.rs`, `main.rs`, `self_test.rs`, `session.rs`, `settings.rs`, `signal.rs`.

Not read: any `SRC/tests/` file not named above, `README.md` and other `Documentation/` pages, lock files, pictures, `.gitignore`.

The runner line references under `DISCOVERY.Engine/SRC/RUNNER/` belong to another repository. Only those lines and their neighbours were checked, not that whole source.

*Part of APK.audio. MIT Licence.*
