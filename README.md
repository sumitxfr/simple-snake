# 🐍 Simple Snake

A classic Snake game built with **vanilla HTML, CSS, and JavaScript** — no frameworks, no build tools, no dependencies. Just open `index.html` in any modern browser and play.

---

## 🎮 Features

- **Classic snake gameplay** on a 20×20 grid — eat the food, grow longer, don't hit the walls or yourself
- **Progressive difficulty** — the snake speeds up as your score grows
- **Levels** — level increases every 3 apples
- **High score saving** — your best score is stored in `localStorage` and persists between sessions
- **Keyboard controls** — arrow keys or WASD
- **Mobile friendly** — swipe to steer, on-screen D-pad and buttons on touch devices
- **Pause & resume** — pause anytime with `P`, `Esc`, or `Space`
- **Auto-pause** when you switch browser tabs
- **Sound effects** — retro beeps for eating, dying, and winning (can be toggled off)
- **Polished visuals** — pulsing glowing food, gradient snake with eyes, subtle grid, crisp rendering on high-DPI screens
- **Win condition** — fill the entire board for a "YOU WIN!" screen

---

## 🚀 How to Play

### Option 1 — Download and open
1. Download or clone this repository
2. Double-click **`index.html`**
3. Play in your browser — that's it!

### Option 2 — Clone with Git
```bash
git clone https://github.com/sumitxfr/simple-snake.git
cd simple-snake
```
Then open `index.html` in your browser.

---

## ⌨️ Controls

| Action | Keyboard | Touch / Mouse |
|---|---|---|
| Move up | `↑` or `W` | Swipe up / ▲ button |
| Move down | `↓` or `S` | Swipe down / ▼ button |
| Move left | `←` or `A` | Swipe left / ◀ button |
| Move right | `→` or `D` | Swipe right / ▶ button |
| Start game | Any direction key, `Space`, or `Enter` | Tap the board / Start button |
| Pause / Resume | `P`, `Esc`, or `Space` | Tap the board / Pause button |
| Restart | `R` (during play), `Space` (after game over) | Tap the board / Restart button |
| Toggle sound | Click the Sound button | Tap the Sound button |

---

## 🕹️ Game Rules

1. Guide the snake to eat the red food.
2. Each apple gives **+1 score** and makes the snake one segment longer.
3. Every apple also makes the snake **slightly faster** (down to a minimum move interval of 60 ms).
4. Your **level** goes up every 3 apples eaten.
5. Hitting a wall or your own body ends the game.
6. Filling all 400 cells of the board wins the game!

---

## 🛠️ Tech Stack

- **HTML5 Canvas** — game rendering
- **Vanilla JavaScript** — game loop (`requestAnimationFrame`), input handling, collision detection
- **CSS** — responsive layout, dark theme, mobile D-pad
- **Web Audio API** — lightweight synthesized sound effects
- **localStorage** — persistent high score and sound preference

No libraries, no frameworks, no installation required.

---

## 📁 Project Structure

```
simple-snake/
├── index.html   # The complete game (HTML + CSS + JS in one file)
└── README.md    # This file
```

---

## 🔧 How It Works

- The game uses a **grid of 20×20 cells** (each cell 20×20 logical pixels on a 400×400 canvas).
- A `requestAnimationFrame` loop accumulates frame time and steps the snake forward every `max(60, 145 − score × 4)` milliseconds — this is what makes the game speed up smoothly.
- The snake is an array of `{x, y}` cells. Each step, a new head is added and the tail is removed (unless an apple was eaten).
- Moving into the cell the tail is just leaving is allowed, so you can safely follow your own tail.
- Collision checks run against the walls and the snake's body (excluding the vacating tail cell).
- Food is placed randomly among all currently free cells.
- Rendering is scaled by `devicePixelRatio` so the game stays sharp on retina and high-DPI displays.

---

## 🌐 Browser Support

Works in all modern browsers:

- Chrome / Edge
- Firefox
- Safari
- Mobile browsers (iOS Safari, Chrome for Android)

---

## 📄 License

This project is open source and free to use, modify, and share.

---

## 👤 Author

**sumitxfr**

- GitHub: [@sumitxfr](https://github.com/sumitxfr)

---

⭐ If you like this project, consider giving it a star!
