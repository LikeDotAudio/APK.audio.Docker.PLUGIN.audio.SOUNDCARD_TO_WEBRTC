# PLUGIN.SOUNDCARD_IN operator manual

← [Manual and Artifacts](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

This plugin captures one sound card and offers it to one WebRTC peer as Opus. The other end is `PLUGIN.SOUNDCARD_OUT`. The two plugins use one room name.

## Before you start

- The broker must run on the node.
- The node needs a sound card at `/dev/snd`.
- Both ends must use the same broker and the same room.
- The default STUN server is a public Google server. Set `stun` to your own server if the node has no internet access.

## Start the plugin

1. Open a terminal in the APK.audio monorepo.
2. Set `APK_SOUNDCARD_DEVICE` if you do not want the host default.
3. Set `APK_SOUNDCARD_ROOM` if you do not want the room `default`.
4. Start the container:

```sh
COMPOSE_PROFILES=sound docker compose -f 'PODS/POD.THICK/PLUGINS/PLUGIN.SOUNDCARD_IN/Docker/docker-compose.yml' up -d --build
```

5. Start `PLUGIN.SOUNDCARD_OUT` with the same room, on this node or another node.

## Choose the card

1. Run the program with `--list-devices`:

```sh
cargo run -p apkaudio-soundcard-to-webrtc -- --list-devices
```

2. Copy the exact name, or a part of the name that matches only one card.
3. Set it in `APK_SOUNDCARD_DEVICE` or `--device`.

## Screen description

The plugin has no screen. Read its state on the bus. The picture shows the signalling form that the source declares.

![Signalling form and audio format in the source](../%F0%9F%93%B8Shots/signal.png)

The picture shows the output of `grep` on `signal.rs` and `format.rs`.

## Operate

1. Read `incoming/state`: `listening` or `unavailable`.
2. Read `incoming/detail` for the card name or the error.
3. Watch the signalling topics if the call does not connect.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| State is `unavailable` | No card opens | Read `detail`; set a suggested device. The plugin retries every 30 seconds |
| The call never connects | The rooms differ | Use the same room on both ends |
| The container restarts after a call | A call ended, or the receiver started again | No action is necessary |
| The call fails to set up | ICE cannot reach the peer | Check the STUN server and the firewall |
| `detail` lists only HDMI devices | The default card has no capture | Set `APK_SOUNDCARD_DEVICE` |

## Limits

- One card connects to one peer in one direction.
- The stream is Opus at 48 kHz stereo, 20 ms frames.
- The signalling is not retained.

*Part of APK.audio. MIT Licence.*
