# Getting Started

## Requirements

- **Python 3.11 or newer** (developed on 3.14)
- **Godot 4.7.2**. On Windows the launcher can download and verify it for you.
- A language model, either local or hosted. See [[AI Setup]].

## Install

```bash
git clone https://github.com/augusto-rehfeldt/lamplight.git
cd lamplight
pip install -r requirements.txt
```

Alternatively, download the source archive from the
[latest release](https://github.com/augusto-rehfeldt/lamplight/releases/latest) and unpack it.

## Launch

```bash
python run_lamplight.py --setup   # Windows: fetch portable Godot 4.7.2 into .cache/godot/
python run_lamplight.py           # play
```

`--setup` downloads the official Godot archive, checks its SHA-512 against the
published checksum file, and extracts only the two executables it needs.

On **macOS or Linux**, install Godot 4.7.2 yourself, then run either:

```bash
python run_lamplight.py --godot /path/to/godot
```

or put `godot` or `godot4` on your `PATH`, and the launcher will find it.

The launcher starts a local Python service that owns saves, rules and AI calls, and
then opens the game. **Keep the launcher running while you play.**

| Flag | Effect |
|---|---|
| `--editor` | Open the project in the Godot editor. Press F5 to play. |
| `--hyper` / `--no-hyper` | Preload or skip the `AW_*` provider from `.env` |
| `--check` | Headless integration test using temporary saves and a mocked AI |
| `--capture` | Write screenshots to `output/lamplight-engine-check/` |
| `--godot PATH` | Use a specific Godot executable |

## First minutes

1. On the title screen, choose **New game**, pick a mode (see [[Game Modes]]) and
   name your save.
2. The **AI setup** screen opens. Choose a provider and press
   **Connect & benchmark** (see [[AI Setup]]).
3. Read the chapter introduction. Then walk to Margot and press **E**.

## Controls

| Action | Input |
|---|---|
| Walk | WASD / arrows, or click the floor |
| Run | Hold Shift |
| Interact / talk | E, or click the person or object |
| Journal, action list, settings | J or Esc |
| Travel | Walk through doors and paths, or click a pin on the village map |

The journal's action list lets you reach every shelf, desk and resident without
walking there. Settings has music and effects volume, **reduced motion** and a
**readable font** option that replaces the pixel font.

## Where your saves are

Everything is stored locally under `output/lamplight-native/`: `library.json` with a
`.bak` backup, and `ai_usage.json`. Saves are written atomically. Each save slot is
separate, so a campaign and a free-play library never mix.
