# 🐦 Flappy Bird — Neon City Edition

A Flappy Bird clone built with **Pygame**, featuring a user login system, 4 playable animal characters, a neon-city visual theme, and a persistent leaderboard.

## ✨ Features

- 🔐 **User accounts** — register and log in (passwords hashed with SHA-256)
- 🐾 **4 characters** — Bird, Frog, Cat, Panda (each hand-drawn with unique animations)
- 🌆 **Neon City graphics** — night-sky gradient, twinkling stars, glowing skyline, crystal pipes
- ⚡ **Score flash** — animated neon pop each time you pass a pipe
- 🏆 **Leaderboard** — top 10 games across all players, saved in SQLite
- 💾 **Persistent data** — high scores and full game history stored locally in `users.db`

## 🎮 How to Play

1. Install the dependency:
   ```bash
   pip install pygame
   ```
2. Run the game:
   ```bash
   python flappy_bird.py
   ```
3. **Register** a new account, then **log in**.
4. **Choose a character** and press **Play!**
5. Press **SPACE** or **click** to flap. Avoid the pipes!

## 🕹️ Controls

| Action | Key |
|--------|-----|
| Flap   | `SPACE` / Mouse click |
| Switch input fields | `Tab` |
| Submit form | `Enter` |

## 🗄️ Data

All data is stored locally in `users.db` (SQLite), which is **not** committed to GitHub:

- `users` table — username, hashed password, personal high score
- `games` table — full history of every game (player, score, character, timestamp)

## 🛠️ Tech Stack

- Python 3
- Pygame 2.6
- SQLite (built-in)

---

🤖 Built with [Claude Code](https://claude.com/claude-code)
