# 👾 Space Invaders

A mobile-first Space Invaders clone built with vanilla HTML5 Canvas and JavaScript — no dependencies, no build step. Play it directly in your browser or install it to your iPhone home screen for a native-app feel.

**Live demo:** `https://<your-username>.github.io/<repo-name>/`

---

## Features

- Smooth canvas-based gameplay
- Touch controls optimized for iPhone (on-screen ◀ ▶ and FIRE buttons)
- Keyboard support for desktop (arrow keys + spacebar)
- Waves of alien invaders that speed up as they're defeated
- Score tracking and lives system
- Installable as a PWA-style app via Safari's "Add to Home Screen"

---

## Playing on iPhone

1. Open the live URL in **Safari**
2. Tap the **Share** button → **Add to Home Screen**
3. Launch from your home screen for full-screen, no-browser-chrome gameplay

**On-screen controls:**
| Button | Action |
|--------|--------|
| ◀ | Move left |
| ▶ | Move right |
| FIRE | Shoot |

**Keyboard controls (desktop):**
| Key | Action |
|-----|--------|
| ← → Arrow keys | Move left / right |
| Spacebar | Shoot |

---

## Deployment (GitHub Pages)

### 1. Create a GitHub repository
- Go to [github.com](https://github.com) → **+** → **New repository**
- Name it anything (e.g. `space-invaders`)
- Set visibility to **Public**
- Click **Create repository**

### 2. Upload the game
- In your new repo click **Add file** → **Upload files**
- Upload `index.html`
- Click **Commit changes**

### 3. Enable GitHub Pages
- Go to **Settings** → **Pages**
- Under **Branch** select `main` and click **Save**
- After ~1 minute your game is live at:
  ```
  https://<your-username>.github.io/<repo-name>/
  ```

---

## Project structure

```
index.html   ← the entire game (HTML + CSS + JS, single file)
README.md    ← this file
DEPLOY.md    ← quick-start deployment guide
```

---

## Built with

- HTML5 Canvas
- Vanilla JavaScript (ES6+)
- No frameworks, no build tools, no dependencies

---

## License

MIT — do whatever you like with it.
