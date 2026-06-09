<template>
  <div class="game-shell" @keydown="onKeyDown" @keyup="onKeyUp" tabindex="0" ref="shellRef">

    <!-- START SCREEN -->
    <div v-if="!gameStarted && !isGameOver" class="start-screen">
      <div class="start-card">
        <div class="logo-mark">
          <!-- SVG pixel character preview -->
          <svg width="64" height="64" viewBox="0 0 64 64" xmlns="http://www.w3.org/2000/svg">
            <rect x="24" y="4"  width="16" height="4"  fill="#00d4ff"/>
            <rect x="20" y="8"  width="24" height="4"  fill="#00d4ff"/>
            <rect x="16" y="12" width="32" height="4"  fill="#00d4ff"/>
            <rect x="16" y="16" width="32" height="4"  fill="#e8eaf0"/>
            <rect x="16" y="20" width="8"  height="4"  fill="#ff4757"/>
            <rect x="40" y="20" width="8"  height="4"  fill="#ff4757"/>
            <rect x="16" y="24" width="32" height="4"  fill="#e8eaf0"/>
            <rect x="20" y="28" width="6"  height="4"  fill="#e8eaf0"/>
            <rect x="38" y="28" width="6"  height="4"  fill="#e8eaf0"/>
            <rect x="20" y="32" width="24" height="4"  fill="#e8eaf0"/>
            <rect x="16" y="36" width="32" height="8"  fill="#00d4ff"/>
            <rect x="12" y="44" width="16" height="8"  fill="#00d4ff"/>
            <rect x="36" y="44" width="16" height="8"  fill="#00d4ff"/>
            <rect x="8"  y="52" width="12" height="4"  fill="#00d4ff"/>
            <rect x="44" y="52" width="12" height="4"  fill="#00d4ff"/>
          </svg>
        </div>
        <h1 class="game-title">PIXEL<span>SURVIVOR</span></h1>
        <p class="game-subtitle">PixelForge Studio · Survival Edition</p>
        <div class="instructions">
          <p>← → Arrow keys to dodge hazards</p>
          <p>Survive as long as you can</p>
        </div>
        <div v-if="highScore > 0" class="high-score-display">
          🏆 Best: <span>{{ highScore }}s</span>
        </div>
        <div class="difficulty-toggle">
          <button
            v-for="d in difficulties"
            :key="d.id"
            :class="['diff-btn', { active: selectedDifficulty === d.id }]"
            @click="selectedDifficulty = d.id"
          >{{ d.label }}</button>
        </div>
        <button class="btn-start" @click="startGame">▶ START GAME</button>
      </div>
    </div>

    <!-- GAME RUNNING -->
    <div v-if="gameStarted && !isGameOver" class="game-wrapper">
      <GameHUD
        :score="score"
        :health="health"
        :survival-time="survivalTime"
        :difficulty-level="difficultyLevel"
      />
      <GameBoard
        :hazards="hazards"
        :player-x="playerX"
        :player-y="playerY"
        :board-width="boardWidth"
        :board-height="boardHeight"
        :particles="particles"
      />
    </div>

    <!-- GAME OVER -->
    <GameOver
      v-if="isGameOver"
      :score="score"
      :survival-time="survivalTime"
      :high-score="highScore"
      @restart="restartGame"
      @menu="goToMenu"
    />

  </div>
</template>

<script>
import { ref, reactive, computed, watch, onUnmounted, onMounted, nextTick } from 'vue'
import GameHUD from './components/GameHUD.vue'
import GameBoard from './components/GameBoard.vue'
import GameOver from './components/GameOver.vue'

export default {
  name: 'App',
  components: { GameHUD, GameBoard, GameOver },

  setup() {
    // ── Board dimensions ──────────────────────────────────────────────────────
    const boardWidth  = ref(480)
    const boardHeight = ref(520)

    // ── Difficulty config ─────────────────────────────────────────────────────
    const difficulties = [
      { id: 'easy',   label: 'EASY',   spawnBase: 1800, speedBase: 2.0, healthLoss: 8  },
      { id: 'normal', label: 'NORMAL', spawnBase: 1200, speedBase: 2.8, healthLoss: 12 },
      { id: 'hard',   label: 'HARD',   spawnBase: 700,  speedBase: 4.0, healthLoss: 18 },
    ]
    const selectedDifficulty = ref('normal')

    const diffConfig = computed(() =>
      difficulties.find(d => d.id === selectedDifficulty.value)
    )

    // ── Game state ────────────────────────────────────────────────────────────
    const gameStarted  = ref(false)
    const isGameOver   = ref(false)
    const score        = ref(0)
    const health       = ref(100)
    const survivalTime = ref(0)
    const difficultyLevel = ref(1)
    const highScore    = ref(0)

    // ── Player ────────────────────────────────────────────────────────────────
    const playerX      = ref(boardWidth.value / 2 - 20)
    const playerY      = ref(boardHeight.value - 80)
    const playerSpeed  = 6
    const keysHeld     = reactive({ left: false, right: false })

    // ── Hazards & particles ───────────────────────────────────────────────────
    const hazards   = ref([])
    const particles = ref([])
    let nextHazardId = 0

    // ── Interval refs ─────────────────────────────────────────────────────────
    let gameLoopId    = null
    let spawnLoopId   = null
    let timerLoopId   = null

    // ── Shell ref for focus ───────────────────────────────────────────────────
    const shellRef = ref(null)

    // ── Computed spawn interval based on difficulty level ─────────────────────
    const currentSpawnInterval = computed(() => {
      const base  = diffConfig.value.spawnBase
      const level = difficultyLevel.value
      return Math.max(300, base - (level - 1) * 120)
    })

    // ── Watch difficulty level to reset spawn timer ───────────────────────────
    watch(difficultyLevel, () => {
      if (gameStarted.value && !isGameOver.value) {
        restartSpawnLoop()
      }
    })

    // ─────────────────────────────────────────────────────────────────────────
    // GAME FUNCTIONS
    // ─────────────────────────────────────────────────────────────────────────

    function startGame() {
      resetState()
      gameStarted.value = true
      isGameOver.value  = false
      nextTick(() => shellRef.value?.focus())
      beginLoops()
    }

    function resetState() {
      score.value         = 0
      health.value        = 100
      survivalTime.value  = 0
      difficultyLevel.value = 1
      hazards.value       = []
      particles.value     = []
      playerX.value       = boardWidth.value / 2 - 20
      playerY.value       = boardHeight.value - 80
      keysHeld.left       = false
      keysHeld.right      = false
    }

    function beginLoops() {
      // Main game loop @ ~60fps
      gameLoopId = setInterval(gameTick, 16)

      // Spawn loop
      restartSpawnLoop()

      // Survival timer (every second)
      timerLoopId = setInterval(() => {
        survivalTime.value++
        score.value++

        // Difficulty scales every 15 seconds
        if (survivalTime.value % 15 === 0) {
          difficultyLevel.value++
        }
      }, 1000)
    }

    function restartSpawnLoop() {
      clearInterval(spawnLoopId)
      spawnLoopId = setInterval(spawnHazard, currentSpawnInterval.value)
    }

    function gameTick() {
      movePlayer()
      moveHazards()
      moveParticles()
      checkCollisions()
    }

    function movePlayer() {
      if (keysHeld.left) {
        playerX.value = Math.max(0, playerX.value - playerSpeed)
      }
      if (keysHeld.right) {
        playerX.value = Math.min(boardWidth.value - 40, playerX.value + playerSpeed)
      }
    }

    function spawnHazard() {
      const types = ['meteor', 'laser', 'spike']
      const type  = types[Math.floor(Math.random() * types.length)]
      const speed = diffConfig.value.speedBase + (difficultyLevel.value - 1) * 0.5 + Math.random() * 1.5

      hazards.value.push({
        id:    nextHazardId++,
        x:     Math.random() * (boardWidth.value - 32),
        y:     -32,
        w:     type === 'laser' ? 14 : 28,
        h:     type === 'laser' ? 40 : 28,
        speed,
        type,
        angle: 0,
      })
    }

    function moveHazards() {
      hazards.value = hazards.value
        .map(h => ({ ...h, y: h.y + h.speed, angle: h.angle + 3 }))
        .filter(h => h.y < boardHeight.value + 40)
    }

    function checkCollisions() {
      const pw = 40, ph = 36
      const px1 = playerX.value + 6
      const py1 = playerY.value + 4
      const px2 = px1 + pw - 12
      const py2 = py1 + ph - 4

      hazards.value = hazards.value.filter(h => {
        const hx1 = h.x + 4
        const hy1 = h.y + 4
        const hx2 = hx1 + h.w - 8
        const hy2 = hy1 + h.h - 8

        const hit = px1 < hx2 && px2 > hx1 && py1 < hy2 && py2 > hy1

        if (hit) {
          health.value = Math.max(0, health.value - diffConfig.value.healthLoss)
          spawnParticles(h.x + h.w / 2, h.y + h.h / 2)
          if (health.value <= 0) triggerGameOver()
          return false
        }
        return true
      })
    }

    function spawnParticles(x, y) {
      for (let i = 0; i < 8; i++) {
        particles.value.push({
          id: Math.random(),
          x, y,
          vx: (Math.random() - 0.5) * 6,
          vy: (Math.random() - 0.5) * 6,
          life: 1.0,
          size: Math.random() * 6 + 2,
        })
      }
    }

    function moveParticles() {
      particles.value = particles.value
        .map(p => ({ ...p, x: p.x + p.vx, y: p.y + p.vy, life: p.life - 0.06 }))
        .filter(p => p.life > 0)
    }

    function triggerGameOver() {
      clearInterval(gameLoopId)
      clearInterval(spawnLoopId)
      clearInterval(timerLoopId)
      gameLoopId = spawnLoopId = timerLoopId = null

      if (survivalTime.value > highScore.value) {
        highScore.value = survivalTime.value
      }

      isGameOver.value  = true
      gameStarted.value = false
    }

    function restartGame() {
      isGameOver.value = false
      startGame()
    }

    function goToMenu() {
      clearInterval(gameLoopId)
      clearInterval(spawnLoopId)
      clearInterval(timerLoopId)
      gameLoopId = spawnLoopId = timerLoopId = null

      isGameOver.value  = false
      gameStarted.value = false
    }

    // ── Keyboard input ────────────────────────────────────────────────────────
    function onKeyDown(e) {
      if (e.key === 'ArrowLeft'  || e.key === 'a') { e.preventDefault(); keysHeld.left  = true }
      if (e.key === 'ArrowRight' || e.key === 'd') { e.preventDefault(); keysHeld.right = true }
    }
    function onKeyUp(e) {
      if (e.key === 'ArrowLeft'  || e.key === 'a') keysHeld.left  = false
      if (e.key === 'ArrowRight' || e.key === 'd') keysHeld.right = false
    }

    // ── Cleanup ───────────────────────────────────────────────────────────────
    onUnmounted(() => {
      clearInterval(gameLoopId)
      clearInterval(spawnLoopId)
      clearInterval(timerLoopId)
    })

    onMounted(() => {
      shellRef.value?.focus()
    })

    return {
      shellRef,
      gameStarted, isGameOver,
      score, health, survivalTime, difficultyLevel, highScore,
      playerX, playerY, boardWidth, boardHeight,
      hazards, particles,
      difficulties, selectedDifficulty,
      startGame, restartGame, goToMenu,
      onKeyDown, onKeyUp,
    }
  }
}
</script>

<style lang="scss">
@use './assets/main.scss' as *;

// ── Shell ─────────────────────────────────────────────────────────────────────
.game-shell {
  width: 100vw;
  height: 100vh;
  @include flex-center;
  background: $color-bg;
  outline: none;
  position: relative;
  overflow: hidden;

  // Scanline overlay for CRT feel
  &::before {
    content: '';
    position: absolute;
    inset: 0;
    background: repeating-linear-gradient(
      to bottom,
      transparent 0px,
      transparent 3px,
      rgba(0, 0, 0, 0.08) 3px,
      rgba(0, 0, 0, 0.08) 4px
    );
    pointer-events: none;
    z-index: 100;
  }
}

// ── Start Screen ──────────────────────────────────────────────────────────────
.start-screen {
  @include flex-center;
  flex-direction: column;

  .start-card {
    @include flex-center;
    flex-direction: column;
    gap: 18px;
    padding: 40px 48px;
    background: $color-surface;
    @include pixel-border($color-primary);
    @include glow($color-primary, 12px);
    border-radius: $radius-lg;
    text-align: center;
    animation: card-in 0.4s ease-out;
  }

  .logo-mark {
    filter: drop-shadow(0 0 8px rgba(#00d4ff, 0.8));
  }

  .game-title {
    font-family: $font-display;
    font-size: 2.8rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    color: $color-text;
    @include glow-text($color-primary);
    line-height: 1;

    span {
      color: $color-primary;
    }
  }

  .game-subtitle {
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: $color-muted;
  }

  .instructions {
    font-size: 0.85rem;
    color: $color-muted;
    line-height: 1.8;

    p { letter-spacing: 0.05em; }
  }

  .high-score-display {
    font-family: $font-display;
    font-size: 0.9rem;
    color: $color-warn;
    @include glow-text($color-warn);
    letter-spacing: 0.1em;

    span { font-weight: 700; }
  }

  .difficulty-toggle {
    display: flex;
    gap: 8px;

    .diff-btn {
      padding: 6px 16px;
      background: transparent;
      @include pixel-border($color-border);
      color: $color-muted;
      font-family: $font-display;
      font-size: 0.75rem;
      letter-spacing: 0.1em;
      cursor: pointer;
      transition: all 0.15s;
      border-radius: $radius-sm;

      &:hover {
        border-color: $color-primary;
        color: $color-primary;
      }

      &.active {
        background: rgba($color-primary, 0.15);
        border-color: $color-primary;
        color: $color-primary;
        @include glow($color-primary, 4px);
      }
    }
  }

  .btn-start {
    margin-top: 4px;
    padding: 12px 40px;
    background: rgba($color-primary, 0.12);
    border: 2px solid $color-primary;
    border-radius: $radius-sm;
    color: $color-primary;
    font-family: $font-display;
    font-size: 1.1rem;
    letter-spacing: 0.2em;
    cursor: pointer;
    transition: all 0.18s;
    @include glow-text($color-primary);

    &:hover {
      background: rgba($color-primary, 0.25);
      @include glow($color-primary, 10px);
      transform: scale(1.04);
    }

    &:active { transform: scale(0.97); }
  }
}

// ── Game wrapper ──────────────────────────────────────────────────────────────
.game-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
}

// ── Animations ────────────────────────────────────────────────────────────────
@keyframes card-in {
  from { opacity: 0; transform: translateY(20px) scale(0.96); }
  to   { opacity: 1; transform: translateY(0)    scale(1);    }
}
</style>
