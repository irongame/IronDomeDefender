# 🛡️ Iron Dome Defender

A 3D low-poly browser game where you operate an Iron Dome defense system and protect a city from incoming rockets. Built with pure HTML, CSS, and JavaScript using Three.js — no build tools, no frameworks, no installation required.

---

## 🎮 Play

Open `IronDomeDefender.html` in any modern browser. That's it.

> **Recommended:** Host it on a web server (GitHub Pages, Netlify, etc.) rather than opening as a local file, so that the lock-on beep sound works correctly.

---

## 🕹️ Controls

### Desktop
| Action | Control |
|--------|---------|
| Aim | Move mouse |
| Fire interceptor | Left click |
| Pause / Resume | `ESC` |

### Mobile & Tablet
| Action | Control |
|--------|---------|
| Aim | Drag on left half of screen (joystick) or right half (free drag) |
| Fire | Tap the **FIRE** button (bottom right) |
| Pause / Resume | Tap the **⏸** button (top right) |

---

## 🚀 How to Play

You are a stationary Iron Dome operator. Rockets are inbound — intercept them before they hit your city.

- **Aim ahead of the rocket**, not at it. Your interceptor missile travels fast but rockets keep moving — lead your shot.
- The **hit % indicator** on your crosshair tells you how accurate your current aim is (100% = perfect intercept trajectory).
- The **lock-on ring** appears and a chirp sounds when you're lined up for a hit.
- Watch the **radar** (bottom right) for incoming threats. Rockets closer to the center are diving toward the city.
- **Bracket markers** appear around visible rockets in the sky, with their distance in meters.
- **Edge arrows** point toward rockets outside your field of view.

---

## ☠️ Enemy Types

| Type | Color | Behavior |
|------|-------|----------|
| Standard | Red | Fast cruise → nose-dive toward city |
| Heavy | Orange | Same as standard, larger |
| Health | Green | Destroy it to gain **+1 life** |
| **Split-Head** | **Purple** | On destruction, splits into 2 slow-falling **Splinters** — destroy both for **+2 lives + bonus score** |

### Split-Head Missiles
The rarest and most rewarding enemy. They begin appearing after **2 minutes** of survival and become more frequent as the game progresses. Recognizable by their **purple color and pulsing halo**. Each splinter has a shrinking countdown ring — if it reaches the ground, you lose a life.

---

## ⭐ Scoring

| Event | Points |
|-------|--------|
| Standard rocket destroyed | 100 × multiplier |
| Heavy rocket destroyed | 100 + (50 × max HP) × multiplier |
| Health rocket destroyed | 150 × multiplier |
| Split-Head destroyed | 100 × multiplier |
| Both splinters destroyed | +800 × multiplier |
| Survival | +9 × multiplier per second |

**Score multiplier** increases by ×0.5 per consecutive intercept (max ×4.0) and resets when a rocket hits the city.

---

## ❤️ Lives

- Start with **3 lives**, maximum **8**.
- Lose a life when a rocket hits the city.
- Gain **+1 life** by destroying a Health (green) rocket.
- Gain **+2 lives** by destroying both splinters from a Split-Head missile.

---

## 📈 Difficulty

The game has 8 escalating difficulty levels that unlock automatically over time:

| Level | Unlocks at | Max rockets | Spawn interval |
|-------|-----------|-------------|----------------|
| 1 | 0s | 1 | 9.0s |
| 2 | 20s | 1 | 7.5s |
| 3 | 45s | 2 | 6.5s |
| 4 | 80s | 2 | 5.5s |
| 5 | 120s | 3 | 4.5s |
| 6 | 170s | 3 | 3.8s |
| 7 | 230s | 4 | 3.2s |
| 8 | 300s | 4 | 2.6s |

---

## 🌆 World

- **Day/night cycle** — a full cycle takes 10 real minutes. Building windows glow blue by day, warm yellow at night. Rockets pulse red at night to remain visible.
- **City** — 44 procedurally placed buildings with rooftop details, blue glass windows, and varying architecture. Includes roads, sidewalks, parked cars, street trees, and a small park with a fountain.
- **Sky** — sun, moon, 1,200 stars, and 28 drifting clouds that shift in color and altitude between day and night.

---

## 🛠️ Technical

- **Engine:** [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) (loaded from CDN)
- **Font:** [Orbitron + Share Tech Mono](https://fonts.google.com) (loaded from Google Fonts)
- **Everything else:** vanilla JS, HTML, CSS — zero dependencies, zero build step
- **File size:** ~105 KB (single `.html` file)
- **Platforms:** Desktop (Chrome, Firefox, Safari, Edge), tablet, mobile

### Running offline
To play with no internet connection, replace the CDN `<script>` tag with a locally downloaded copy of `three.min.js`. The Google Fonts will fall back to system monospace fonts gracefully.

### Hosting on GitHub Pages
1. Push `IronDomeDefender.html` (and optionally this README) to a repository
2. Go to **Settings → Pages**
3. Set source to your branch, root folder
4. Your game will be live at `https://<username>.github.io/<repo>/IronDomeDefender.html`

---

## 📁 Files

```
IronDomeDefender.html   ← The entire game (self-contained)
README.md               ← This file
```

---

## 🎯 Tips

- During **CRUISE phase** (rocket flying level), rockets are slower and easier to intercept — don't wait for the dive.
- The **radar blip** pulses slowly during cruise and goes solid during dive — use it to prioritize.
- **Split-Head missiles** look almost identical to standard rockets. Watch for the purple tint and subtle glow.
- On mobile, the **joystick** anchors wherever you first touch — pick a comfortable spot on the left side of the screen.
- Your high score is saved locally in the browser between sessions.
