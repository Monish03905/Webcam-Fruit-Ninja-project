# Webcam Fruit Ninja 🍉⚔️

A touchless take on Fruit Ninja: your webcam becomes the slicing arena. MediaPipe tracks your index fingertip, OpenCV composites the fruit and blade trail over the camera feed, and a small physics loop handles the throws, gravity, bombs, lives and combos.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-rendering-5C3EE8?logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-0097A7)
![License](https://img.shields.io/badge/license-MIT-green)

## Features

- **Hand tracking** — MediaPipe Hands follows the index fingertip with smoothing, so slices feel like a blade rather than a cursor.
- **Arcade physics** — fruit launches from the bottom, arcs under gravity and falls back; spawn interval accelerates as your score climbs.
- **15 fruit types** — each with its own sprite scale and point value (watermelon and pineapple are worth the most).
- **Lives, bombs and combos** — three lives, a rising bomb probability, a 1.1 s combo window that ramps the multiplier, and an instant fail if you nick a bomb.
- **Presentation** — wood-tone HUD, golden blade trail, splash effects, combo callouts and a game-over screen.
- **Quick controls** — `Q` quits, `R` restarts after game over.

## Requirements

- Python 3.10+
- A webcam
- Packages in `requirements.txt` (`opencv-python`, `mediapipe`, `numpy`)

## Run

```bash
git clone https://github.com/Monish03905/Webcam-Fruit-Ninja-project.git
cd Webcam-Fruit-Ninja-project

python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install -r requirements.txt
python -m src.main
```

Allow camera access, then move your index finger through the fruit. Press `Q` in the game window to quit.

## Project structure

```text
src/
  main.py          Game loop and state
  config.py        Camera, physics, scoring and spawn tuning
  hand_tracker.py  MediaPipe hands wrapper (fingertip + smoothing)
  game_objects.py  Fruit, bomb, splash and combo models
  ui_overlay.py    HUD, blade trail and game-over rendering
  asset_utils.py   Loads/regenerates sprites under assets/
assets/            18 procedurally generated PNG sprites
requirements.txt
```

## Tuning

All gameplay knobs live in [`src/config.py`](src/config.py):

| Setting | Effect |
| --- | --- |
| `CAMERA_INDEX`, `CAMERA_WIDTH/HEIGHT` | Camera selection and resolution |
| `INITIAL_SPAWN_INTERVAL`, `MIN_SPAWN_INTERVAL`, `SPAWN_ACCELERATION` | Difficulty ramp |
| `GRAVITY`, `MIN_THROW_SPEED`, `MAX_THROW_SPEED` | Fruit arcs |
| `STARTING_LIVES`, `BOMB_PROBABILITY_*` | Forgiving vs. brutal runs |
| `COMBO_WINDOW`, `MAX_COMBO` | Combo scoring |

## Troubleshooting

- **Camera won’t open** — change `CAMERA_INDEX` in `config.py`; make sure no other app holds the camera.
- **Slices not registering** — improve lighting and keep your whole hand in frame.
- **Low FPS** — reduce `CAMERA_WIDTH`/`CAMERA_HEIGHT`.
- **Missing sprites** — delete `assets/` and let `asset_utils.py` regenerate it on the next run.

## License

MIT — see [LICENSE](LICENSE).
