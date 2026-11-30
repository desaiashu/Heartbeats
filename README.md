# Heartbeats

A [Songbird](https://tivra.com) project.

| | |
|---|---|
| Tempo | 120 BPM |
| Meter | 4/4 |
| Tracks | 45 |
| Clips | 615 |
| Plugins | 130 |
| Automation lanes | 0 |

## Tracks

- Atmosphere
- 2-Group
- Audio
- Audio
- Audio
- Audio
- Audio
- Pad
- Pad
- Pad
- 11-Kaiser Permanente San Francisco Medical Center
- 12-Group
- sidechain
- kick
- kick
- 16-KORG MS-20 V
- piano
- bass
- snare
- midi
- matriarch -m
- juno -m
- sub37 -m
- polybrute -m
- piano -m
- juno -e
- heartbeat
- heartbeat
- 29-Skaka
- 30-Group
- Audio
- Audio
- Audio
- Audio
- Audio
- matriarch
- sub37
- 38-Surge
- Audio
- Audio
- Audio
- Audio
- A-hall
- B-plate
- C-delay

## Layout

- `bird/` — one generated `.bird` per arrangement: its sections, tracks and clips as readable notation. Rewritten on every save; edits belong in the app.
- `entities/` — content keyed by stable id (clips, plugins, automation, channels). Each file stays whole until it grows large, then transparently shards into `entities/<type>/NN.json` so merges stay size-independent.
- `spaces/` — projections that place entities (arrangement rows, mixer bus) plus per-user workspaces under `spaces/users/<id>.json` (open tabs, active tab, playback scope).
- `state/` — global project state (transport, settings, sections, …).
- `samples/` & `visuals/` — media payloads, stored in R2 (see `manifest.json`).
