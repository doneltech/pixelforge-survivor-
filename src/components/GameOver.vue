<template>
  <div class="game-over">
    <div class="game-over__card">
      <!-- Icon -->
      <div class="game-over__icon">
        <svg width="56" height="56" viewBox="0 0 56 56" xmlns="http://www.w3.org/2000/svg">
          <!-- Broken helmet -->
          <rect x="16" y="8"  width="24" height="4"  fill="#ff4757"/>
          <rect x="12" y="12" width="32" height="4"  fill="#ff4757"/>
          <rect x="10" y="16" width="36" height="8"  fill="#8e0000" opacity="0.7"/>
          <rect x="12" y="24" width="32" height="4"  fill="#ff4757"/>
          <!-- Crack -->
          <line x1="28" y1="8" x2="22" y2="28" stroke="#fff" stroke-width="2" opacity="0.6"/>
          <line x1="22" y1="20" x2="18" y2="28" stroke="#fff" stroke-width="1" opacity="0.4"/>
        </svg>
      </div>

      <h2 class="game-over__title">GAME OVER</h2>
      <p class="game-over__sub">Your mission ends here, soldier.</p>

      <div class="game-over__stats">
        <div class="stat">
          <span class="stat__label">Survived</span>
          <span class="stat__value stat__value--time">{{ formattedTime }}</span>
        </div>
        <div class="stat stat--main">
          <span class="stat__label">Final Score</span>
          <span class="stat__value stat__value--score">{{ score }}</span>
        </div>
        <div class="stat" v-if="isNewRecord">
          <span class="stat__label">Best</span>
          <span class="stat__value stat__value--best">🏆 NEW RECORD!</span>
        </div>
        <div class="stat" v-else>
          <span class="stat__label">Best Score</span>
          <span class="stat__value stat__value--hs">{{ highScore }}s</span>
        </div>
      </div>

      <div class="game-over__actions">
        <button class="btn btn--primary" @click="$emit('restart')">▶ PLAY AGAIN</button>
        <button class="btn btn--ghost"   @click="$emit('menu')">↩ MENU</button>
      </div>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'GameOver',
  emits: ['restart', 'menu'],
  props: {
    score:       { type: Number, required: true },
    survivalTime:{ type: Number, required: true },
    highScore:   { type: Number, required: true },
  },
  setup(props) {
    const formattedTime = computed(() => {
      const m = Math.floor(props.survivalTime / 60)
      const s = props.survivalTime % 60
      return `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`
    })

    const isNewRecord = computed(() =>
      props.survivalTime > 0 && props.survivalTime >= props.highScore
    )

    return { formattedTime, isNewRecord }
  }
}
</script>

<style lang="scss">
@use '../assets/main.scss' as *;

.game-over {
  position: fixed;
  inset: 0;
  @include flex-center;
  background: rgba($color-bg, 0.88);
  backdrop-filter: blur(6px);
  z-index: 50;
  animation: fade-in 0.3s ease;

  &__card {
    @include flex-center;
    flex-direction: column;
    gap: 20px;
    padding: 40px 52px;
    background: $color-surface;
    @include pixel-border($color-accent);
    @include glow($color-accent, 14px);
    border-radius: $radius-lg;
    text-align: center;
    animation: card-up 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
    min-width: 320px;
  }

  &__icon {
    filter: drop-shadow(0 0 8px rgba(#ff4757, 0.8));
  }

  &__title {
    font-family: $font-display;
    font-size: 2.4rem;
    font-weight: 700;
    letter-spacing: 0.18em;
    color: $color-accent;
    @include glow-text($color-accent);
  }

  &__sub {
    font-size: 0.8rem;
    color: $color-muted;
    letter-spacing: 0.08em;
    margin-top: -8px;
  }

  &__stats {
    display: flex;
    gap: 24px;
    align-items: flex-end;
    justify-content: center;
    width: 100%;
  }

  &__actions {
    display: flex;
    gap: 12px;
    flex-direction: column;
    width: 100%;
  }
}

// Stat block
.stat {
  display: flex;
  flex-direction: column;
  gap: 4px;
  align-items: center;

  &--main { transform: scale(1.1); }

  &__label {
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: $color-muted;
    font-family: $font-display;
  }

  &__value {
    font-family: $font-display;
    font-size: 1.6rem;
    font-weight: 700;

    &--score {
      font-size: 2.2rem;
      color: $color-success;
      @include glow-text($color-success);
    }

    &--time {
      color: $color-primary;
      @include glow-text($color-primary);
    }

    &--best {
      font-size: 0.85rem;
      color: $color-warn;
      @include glow-text($color-warn);
      letter-spacing: 0.05em;
    }

    &--hs {
      color: $color-warn;
      @include glow-text($color-warn);
    }
  }
}

// Buttons
.btn {
  padding: 12px 24px;
  border-radius: $radius-sm;
  font-family: $font-display;
  font-size: 0.9rem;
  letter-spacing: 0.15em;
  cursor: pointer;
  transition: all 0.18s;

  &--primary {
    background: rgba($color-success, 0.12);
    border: 2px solid $color-success;
    color: $color-success;
    @include glow-text($color-success);

    &:hover {
      background: rgba($color-success, 0.25);
      @include glow($color-success, 8px);
      transform: scale(1.03);
    }
  }

  &--ghost {
    background: transparent;
    border: 2px solid $color-border;
    color: $color-muted;

    &:hover {
      border-color: $color-muted;
      color: $color-text;
    }
  }

  &:active { transform: scale(0.97); }
}

@keyframes fade-in {
  from { opacity: 0; }
  to   { opacity: 1; }
}

@keyframes card-up {
  from { opacity: 0; transform: translateY(30px) scale(0.9); }
  to   { opacity: 1; transform: translateY(0)    scale(1);   }
}
</style>
