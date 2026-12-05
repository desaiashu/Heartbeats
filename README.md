# Heartbeats

A [Songbird](https://tivra.com) project.

| | |
|---|---|
| Tempo | 120 BPM |
| Meter | 4/4 |
| Tracks | 68 |
| Clips | 675 |
| Plugins | 206 |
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
- Pad (Perform)
- Pad
- Pad (Perform)
- Pad
- Pad (Perform)
- 11-Kaiser Permanente San Francisco Medical Center
- 12-Group
- sidechain
- sidechain (Perform)
- kick
- kick (Perform)
- kick
- kick (Perform)
- 16-KORG MS-20 V
- piano
- piano (Perform)
- bass
- bass (Perform)
- snare
- snare (Perform)
- midi
- matriarch -m
- juno -m
- sub37 -m
- sub37 -m (Perform)
- polybrute -m
- polybrute -m (Perform)
- piano -m
- juno -e
- heartbeat
- heartbeat (Perform)
- heartbeat
- heartbeat (Perform)
- 29-Skaka
- 29-Skaka (Perform)
- 30-Group
- Audio
- Audio (Perform)
- Audio
- Audio (Perform)
- Audio
- Audio (Perform)
- Audio
- Audio (Perform)
- Audio
- matriarch
- matriarch (Perform)
- sub37
- sub37 (Perform)
- 38-Surge
- 38-Surge (Perform)
- Audio
- Audio (Perform)
- Audio
- Audio (Perform)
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
