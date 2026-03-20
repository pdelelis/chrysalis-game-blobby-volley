# Blobby Volley — Recreation Brief

## Overview
Faithful recreation of the classic Blobby Volley game (original released November 2000) as a modern HTML5/Canvas web game. Single-page application, no build tools required — pure HTML/CSS/JS.

## Game Design (faithful to original)

### Visual Design
- **Resolution**: 800x600 canvas, responsive scaling
- **Background**: Beach/outdoor scene with sky gradient, sand ground, maybe clouds
- **Blobs**: Semi-circular/dome shaped characters (~80px wide, ~60px tall dome), one on each side
  - Left blob: RED (player 1)
  - Right blob: BLUE (player 2 / CPU)
  - Blobs have two small circular "eyes" (white with black pupils)
  - Slight squash/stretch animation when jumping or landing
  - Blobs cast a small shadow on the ground
- **Net**: Thin vertical pole in the center with a small horizontal top piece (~5px wide, reaching from ground up about 40% of play area height)
- **Ball**: Yellow/white circle (~20px radius) with subtle rotation visual
- **Ground**: Sandy/brown strip at the bottom
- **Score**: Displayed at top center, "SCORE_LEFT : SCORE_RIGHT" in a retro/pixel-ish font
- **Overall feel**: Bright, cheerful, simple — faithful to the 2000s freeware aesthetic

### Game Rules (exact Blobby Volley rules)
1. First to **15 points** wins, BUT must have a **2-point lead** (deuce system)
2. Points can ONLY be scored by the **serving** player
3. If the receiving player commits a fault → service changes (no point scored, just service change)
4. **Faults**:
   - Ball touches the ground on your side
   - You touch the ball more than **3 times** in a row (the serve counts as touch #1)
5. Ball can bounce off **screen edges** (left/right walls) — this is legal and strategic
6. Ball bounces off the **top** of the net

### Physics
- **Gravity** on ball and blobs (blobs jump and fall back)
- **Ball-blob collision**: Ball bounces off the top curved surface of the blob (header-style). The angle depends on where on the blob the ball hits — hitting the edge sends it more sideways, hitting center sends it more upward
- **Ball-net collision**: Ball bounces off net top and sides
- **Ball-wall collision**: Ball bounces off left/right screen edges
- **Ball-ground collision**: Ball hitting the ground = fault (point or service change)
- **Blob movement**: Left/right at constant speed, jump with initial upward velocity then gravity pulls back down
- **No arms**: Blobs can only interact with ball via their dome "head"

### Controls
- **Player 1 (left, red)**:
  - A / D = move left/right
  - W = jump
- **Player 2 (right, blue)** — in 2-player mode:
  - Arrow Left / Arrow Right = move left/right
  - Arrow Up = jump
- **Shared**:
  - Space = start game / serve
  - P = pause
  - Escape = back to menu

### Game Modes
1. **vs CPU** — Player 1 vs AI opponent
   - AI should be decent but beatable: tracks ball position, moves toward it, jumps when ball is close and above
   - AI has slight reaction delay and imperfect positioning to keep it fair
2. **2 Players** — Local multiplayer on same keyboard

### UI Flow
1. **Title Screen**: "BLOBBY VOLLEY" title, retro styled
   - "vs Computer" button
   - "2 Players" button
   - Simple instructions shown at bottom
2. **Game Screen**: The actual game with score at top
   - Show touch counter for each player (small number near blob, 0-3)
   - Show who is serving (small arrow or ball icon near serving player)
3. **Game Over Screen**: "Player X Wins!" overlay
   - "Play Again" button
   - "Menu" button

### Sound (optional stretch)
- No sound required for v1, but structure code to allow adding it later

## Technical Requirements
- **Single `index.html` file** with embedded CSS and JS (or minimal separate files)
- **HTML5 Canvas** for rendering
- **requestAnimationFrame** game loop with fixed timestep physics
- **No dependencies** — pure vanilla JS
- **Responsive**: Canvas scales to fit viewport while maintaining aspect ratio
- **Mobile-friendly**: Touch controls as stretch goal but not required for v1

## File Structure
```
/data/.openclaw/workspace/projects/blobby-volley/
├── index.html          # Main game file
├── BRIEF.md           # This file
└── README.md          # Project readme
```

## Deliverable
A working, playable game in `index.html` that can be opened directly in a browser. The game should be fun, faithful to the original Blobby Volley feel, and polished enough to publish.
