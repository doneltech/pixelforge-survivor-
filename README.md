# PixelSurvivor — PixelForge Studio

**Name:** [MUGISHA DON DONEL]
---

## 🔗 Links

- **Live URL:** *(https://magnificent-marzipan-664e04.netlify.app/)*
- **GitHub:** *(https://github.com/doneltech/pixelforge-survivor-)*

---

## 🎮 Game Overview

PixelSurvivor is a browser-based survival game built with Vue 3 and Vite. A pixel-art astronaut dodges three types of falling hazards — meteors, laser bolts, and spike mines — while the spawn rate accelerates every 15 seconds.

---

## 🕹️ Chosen Interaction Model

**Keyboard dodge mechanic (← / → arrow keys)**

I chose keyboard left/right movement because it mirrors the classic *Dodge the Creeps* arcade pattern, which is immediately intuitive for a non-technical youth audience — press left to go left, press right to go right. This model requires zero instruction beyond a single on-screen label. Touch-based swiping was considered but rejected because it introduces a delay between intent and action on mobile browsers. Purely timer-based auto-dodge was also considered, but it removes player agency, which reduces engagement in a 60-second demo context.

---

## 🏗️ Component Architecture

```
App.vue
├── GameHUD.vue      — score, health bar, survival timer, difficulty level
├── GameBoard.vue    — SVG game area: player character, hazards, particles
└── GameOver.vue     — game-over overlay: final score, restart, menu
```

**State management lives entirely in `App.vue`** using `ref()` and `reactive()`. All child components receive state as props; only `GameOver` emits events back (`restart`, `menu`). No Pinia or Vuex needed for a project of this scope.

---

## ⚡ Vue Concepts Used

| Feature | Implementation |
|---|---|
| `ref()` / `reactive()` | Score, health, playerX/Y, hazards array, keysHeld |
| `computed()` | `formattedTime`, `healthClass`, `currentSpawnInterval`, `diffConfig` |
| `watch()` | Restarts spawn `setInterval` when `difficultyLevel` increments |
| `setInterval` / `onUnmounted` | Game loop, spawn loop, survival timer all cleared on unmount |
| `v-if` | Start screen / game board / game over toggling |
| `emit` | GameOver emits `restart` and `menu` events to App.vue |
| `<style lang="scss">` | All styles use SCSS variables, nesting, and mixins |

---

## 🎨 Difficulty Settings (Bonus Feature)

Three difficulty presets are available on the start screen:

| Mode | Spawn Base | Hazard Speed | Health Loss Per Hit |
|------|-----------|-------------|---------------------|
| Easy   | 1800ms | 2.0 + random | 8  |
| Normal | 1200ms | 2.8 + random | 12 |
| Hard   | 700ms  | 4.0 + random | 18 |

A **high-score tracker** is also included, stored in Vue state (resets on page refresh).

---

## 🛠️ Tech Stack

- **Vue 3** (Composition API, `<script>` options style for marker clarity)
- **Vite** (scaffold, dev server, production build)
- **SVG** (game board rendering — chosen over Canvas because Vue's reactive bindings map cleanly to SVG attributes, avoiding a manual `requestAnimationFrame` redraw cycle)
- **SCSS** (variables, nesting, `@mixin glow`, `@mixin pixel-border`, `@mixin flex-center`)
- **Netlify** (deployment via GitHub integration)

---

## 🚧 Challenge Encountered

**Difficulty scaling with dynamic spawn intervals**

The hardest part was correctly resetting `setInterval` when the difficulty level changed. Initially I tried modifying a computed interval value and assuming the existing `setInterval` would pick it up — it doesn't, because `setInterval` captures the delay at creation time.

**Solution:** I used `watch(difficultyLevel, () => restartSpawnLoop())` which calls `clearInterval` on the old spawn timer and starts a fresh one with the new computed interval. This is clean and avoids any timer drift.

---

## 📁 Setup & Run

```bash
npm install
npm run dev      # development server at localhost:5173
npm run build    # production build → /dist
npm run preview  # preview production build locally
```

---

## 🚀 Deployment

1. Run `npm run build` — confirm `/dist` folder generates with no errors.
2. Push to a public GitHub repo.
3. In Netlify: **Add new site → Import from GitHub** → select repo.
4. Build command: `npm run build`
5. Publish directory: `dist`
6. Click **Deploy site**.

---

*Built for PixelForge Studio · Youth Coding Camp Prototype · 2026*
