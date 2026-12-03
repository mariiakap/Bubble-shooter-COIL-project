# Bubble Fantasy Shooter

## 1. Game Overview

Bubble Fantasy Shooter is a classic bubble shooter game developed in Python using the Pygame library. The player shoots colored bubbles toward the upper part of the board to connect groups of at least three bubbles of the same color. Once all bubbles have been cleared, the level is completed.

The game offers six themed worlds with procedurally generated graphics — no external files need to be downloaded:

- 🎄 **Christmas** — Christmas-themed elements (Christmas trees, presents, snowmen)
- 🐣 **Easter** — Easter-themed elements (Easter eggs, bunnies, flowers)
- 🌲 **Forest** — forest-themed elements (mushrooms, acorns, pine trees)
- 🦋 **Butterflies** — butterflies and flower fields
- 🎃 **Halloween** — pumpkins, ghosts, bats
- 🐚 **Underwater** — underwater-themed elements (fish, seashells, turtles)

## 2. System Requirements

| Requirement | Description |
|---|---|
| Operating system | Windows (WSL with Ubuntu) or any other system with Python |
| Python | Version 3.7 or later |
| Library | `pygame` (installed via `pip`) |
| X11 server | Required only when running through WSL (VcXsrv / MobaXterm) |

## 3. Installation and Launch

### Step 1 — Installing Dependencies (WSL)

Run the following commands in your WSL terminal:

```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip

mkdir "your folder" && cd "your folder"

python3 -m venv bubbles
source bubbles/bin/activate

sudo apt install python3-dev libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev libportmidi-dev libfreetype6-dev libjpeg-dev libpng-dev build-essential -y

python3 -m pip install pygame

python bubble_shooter_final.py
```

## 4. Controls

### Basic Controls

| Key / Action | Description |
|---|---|
| Mouse | Aiming |
| Left mouse button / Space | Shoot |
| A / D or ← / → | Fine angle adjustment |
| Esc | Exit the game |

### In-Game Settings

| Key | Description |
|---|---|
| T | Switch visual theme |
| M | Switch game mode |
| C | Reset the number of colors to 3 |
| + / - | Increase / decrease the number of colors (3–10) |
| P | Pause / resume |
| R | Restart the game |
| 1 / 2 / 3 | Difficulty level: Easy / Normal / Hard |
| Shift + D | Switch difficulty |
| F11 or Alt + Enter | Fullscreen / windowed mode |

## 5. Game Modes

| Mode | Description |
|---|---|
| **CLASSIC** | Classic gameplay with no time limit |
| **RUSH** | Fast-paced mode — the ceiling descends after just 3 missed shots |
| **BLITZ 60** | 60 seconds to clear all bubbles |
| **BLITZ 120** | 120 seconds to clear all bubbles |
| **CHALLENGE 180** | 180 seconds — running out of time means losing the level |

## 6. Gameplay Rules

1. **Matching bubbles** — Shoot bubbles onto the board. If a group of 3 or more bubbles of the same color is formed as a result of a hit, those bubbles are cleared.
2. **Falling bubbles** — Bubbles detached from the rest of the board (not connected to the ceiling) automatically fall and award bonus points.
3. **Descending ceiling** — After a specified number of missed shots, the board moves downward:
   - **Easy:** every 8 shots
   - **Normal:** every 6 shots
   - **Hard:** every 4 shots
   - **Rush:** every 3 shots
4. **Losing** — The game is lost when bubbles touch the danger line or time runs out in timed modes.
5. **Winning** — Clear all bubbles from the board. In timed modes, the remaining time is added to the score as a bonus.
6. **Combo** — Consecutive hits without an intervening delay multiply the score: `(combo - 1) × 25`.

## 7. Scoring System

| Item | Points |
|---|---:|
| 1 bubble in a group | 10 points |
| 1 falling bubble (orphan) | 20 points |
| Combo bonus | 25 points for each combo level |
| Time bonus (timed modes) | 5 points for each second remaining |
