# 🏐 Blobby Volley

A faithful HTML5 recreation of the classic **Blobby Volley** game (originally released November 2000).

## Play

Open `index.html` in any modern browser. No build step, no dependencies.

## Game Rules

- First to **15 points** wins (with a **2-point lead** required)
- Only the **serving player** can score points
- If the receiving player faults → service changes (no point scored)
- Maximum **3 touches** per side (the serve counts as touch #1)
- Ball can bounce off **walls** (screen edges) — this is legal and strategic

### Faults
- Ball touches the ground on your side
- You touch the ball more than 3 times in a row

## Controls

| Action | Player 1 (Red) | Player 2 (Blue) |
|--------|----------------|-----------------|
| Move Left | A | ← |
| Move Right | D | → |
| Jump | W | ↑ |

- **Space** — Serve the ball
- **P** — Pause/Resume

## Game Modes

- **VS Computer** — Play against an AI opponent
- **2 Players** — Local multiplayer on the same keyboard

## Tech

- Pure HTML5 Canvas + vanilla JavaScript
- No dependencies, no build tools
- Single file (`index.html`)
- Responsive scaling to any viewport size
- ~600 lines of code

## Credits

Inspired by the original [Blobby Volley](https://en.wikipedia.org/wiki/Blobby_Volley) by Daniel Skoraszewsky (2000).
