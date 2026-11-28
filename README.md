# Living Bot — Virtual Cat

A small virtual-pet game built with **Python** and **Pygame**. Take care of a pet named Pixel by feeding it, playing with it, and letting it sleep. Its hunger, energy, and happiness stats change as you interact with it and as time passes.

## Features

- A simple on-screen virtual pet named **Pixel**.
- Feed, play, and sleep actions.
- Hunger, energy, and happiness statistics.
- Visual status bars for each stat.
- Stats change in response to player actions.
- Periodic status updates: hunger increases and happiness decreases over time.
- Optional background music and action sound effects. The game continues without the audio files.

## Tech stack

- Python 3.13+
- Pygame 2.6.1

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/sharon-sha/living_bot.git
cd living_bot
```

### 2. Create and activate a virtual environment

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows (PowerShell):

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install pygame==2.6.1
```

### 4. Run the game

```bash
python main.py
```

## Controls

| Key | Action |
| --- | --- |
| `F` | Feed Pixel |
| `P` | Play with Pixel |
| `S` | Let Pixel sleep |
| Close window | Quit the game |

## How the pet stats work

The pet starts with each stat at 50.

| Stat | Meaning | Actions |
| --- | --- | --- |
| Hunger | 0 = full, 100 = very hungry | Feeding reduces hunger by 20. Playing and sleeping increase hunger. |
| Energy | 0 = exhausted, 100 = fully rested | Playing reduces energy by 15. Sleeping restores 40. |
| Happiness | 0 = unhappy, 100 = very happy | Playing increases happiness by 20. Happiness decreases over time. |

Every three seconds, hunger increases by 5 and happiness decreases by 5. Stat values are kept within their 0–100 range.

## Optional audio files

The game looks for these files:

```text
assets/
└── sounds/
    ├── bg_music.mp3
    ├── eat.mp3
    └── meow.mp3
```

If the audio files are unavailable, the game continues without the corresponding sounds.

## Project structure

```text
living_bot/
├── main.py           # Game window, event loop, UI, and audio
├── pet.py            # Pet stats and feed/play/sleep behavior
├── constants.py      # Shared constants
├── assets/
│   └── sounds/       # Optional audio assets
├── pyproject.toml    # Project metadata and dependencies
└── README.md
```

## What I practised

- Building an interactive desktop application with Pygame.
- Organizing behavior into Python classes.
- Handling keyboard events and timed events.
- Managing state and keeping values within defined limits.
- Drawing a simple interface with status bars.
- Loading optional audio assets with graceful fallback behavior.

## Possible improvements

- Add animations and different pet expressions.
- Save pet stats so they persist between sessions.
- Add more activities and item types.
- Add a visible sleep state and feedback for each action.

## License

No license is currently specified for this repository. Contact the repository owner before reusing or redistributing the code.
