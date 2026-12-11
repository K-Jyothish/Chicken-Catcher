# 🐔 Catch the Chicken — A Reflex Game in Pygame

![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.x-green)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)

A fast-paced arcade game: a jittery chicken jumps around the screen and you have **5 seconds** to click it before it escapes. Every catch scores a point, every 10 catches adds time to the clock, and three missed clicks end the game.

---

## 🎮 Gameplay

| Rule | Value |
|---|---|
| Game timer | 45 s, **+10 s for every 10 catches** |
| Time to catch each chicken | 5 s, or it escapes and the game ends |
| Missed clicks allowed | 2 (the 3rd miss ends the game) |
| Score | 1 point per catch, best score saved between sessions |

The chicken **vibrates** by up to ±15 px every frame, which makes it harder to hit.

## ✨ Features

- Random chicken placement and jitter
- Two timers: the game clock and a per-chicken clock
- Persistent high score (`leaderboard.txt`) with a new-high-score message
- Sound effects and background music
- Pause, restart and quit controls
- Clear error messages for missing assets

## ⌨️ Controls

| Input | Action |
|---|---|
| <kbd>Enter</kbd> | Start |
| Mouse click | Catch the chicken |
| <kbd>P</kbd> | Pause |
| <kbd>R</kbd> | Restart after game over |
| <kbd>Q</kbd> | Quit after game over |

## 🚀 Run it

```bash
git clone https://github.com/K-Jyothish/Chicken-Catcher.git
cd Chicken-Catcher/catch_the_chicken
pip install pygame
python catch_the_chicken.py
```

Run it from inside `catch_the_chicken/`: the game loads its images and sounds from the current folder.

## 🗂️ Project structure

```
catch_the_chicken/
├── catch_the_chicken.py   # game loop, timers, scoring, input
├── chicken.png            # sprite (scaled to 50×50)
├── catch_sound.wav
├── game_over.wav
├── background_music.wav
└── leaderboard.txt        # high score (created automatically)
```

## 🛠️ Technical notes

- Built with Pygame: 800×600 window, 30 FPS game loop
- Timers use `pygame.time.get_ticks()`

## 🔮 Ideas

- Difficulty levels (faster chicken, shorter timer)
- Top-10 leaderboard with player names
- Package as a standalone executable with PyInstaller

## 📜 License

MIT License – see [LICENSE](LICENSE).
