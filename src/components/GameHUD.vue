<template>
  <div class="hud">
    <div class="hud__left">
      <div class="hud__label">SCORE</div>
      <div class="hud__value hud__value--score">{{ score }}</div>
    </div>

    <div class="hud__center">
      <div class="hud__label">HEALTH</div>
      <div class="hud__health-bar">
        <div
          class="hud__health-fill"
          :style="{ width: health + '%' }"
          :class="healthClass"
        ></div>
      </div>
      <div class="hud__health-text">{{ health }}%</div>
    </div>

    <div class="hud__right">
      <div class="hud__label">TIME</div>
      <div class="hud__value hud__value--time">{{ formattedTime }}</div>
      <div class="hud__level">LV {{ difficultyLevel }}</div>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'GameHUD',
  props: {
    score:          { type: Number, required: true },
    health:         { type: Number, required: true },
    survivalTime:   { type: Number, required: true },
    difficultyLevel:{ type: Number, required: true },
  },
  setup(props) {
    const formattedTime = computed(() => {
      const m = Math.floor(props.survivalTime / 60)
      const s = props.survivalTime % 60
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
    })

    const healthClass = computed(() => {
      if (props.health > 60) return 'health--good'
      if (props.health > 30) return 'health--warn'
      return 'health--critical'
    })

    return { formattedTime, healthClass }
  }
}
</script>

<style lang="scss">
@use '../assets/main.scss' as *;

.hud {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 480px;
  padding: 10px 16px;
  background: $color-surface;
  border: 2px solid $color-border;
  border-bottom: none;
  border-radius: $radius-sm $radius-sm 0 0;
  font-family: $font-display;

  &__label {
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    color: $color-muted;
    margin-bottom: 3px;
  }

  &__value {
    font-size: 1.3rem;
    font-weight: 700;
    letter-spacing: 0.08em;

    &--score {
      color: $color-success;
      @include glow-text($color-success);
    }

    &--time {
      color: $color-primary;
      @include glow-text($color-primary);
    }
  }

  &__center {
    flex: 1;
    max-width: 200px;
    margin: 0 16px;
    text-align: center;
  }

  &__health-bar {
    width: 100%;
    height: 10px;
    background: rgba(255, 255, 255, 0.08);
    border-radius: 5px;
    overflow: hidden;
    border: 1px solid $color-border;
  }

  &__health-fill {
    height: 100%;
    border-radius: 5px;
    transition: width 0.2s ease, background 0.3s ease;

    &.health--good     { background: $color-success; box-shadow: 0 0 8px rgba($color-success, 0.7); }
    &.health--warn     { background: $color-warn;    box-shadow: 0 0 8px rgba($color-warn, 0.7); }
    &.health--critical {
      background: $color-accent;
      box-shadow: 0 0 8px rgba($color-accent, 0.7);
      animation: pulse-red 0.5s ease infinite alternate;
    }
  }

  &__health-text {
    font-size: 0.65rem;
    color: $color-muted;
    margin-top: 3px;
    letter-spacing: 0.05em;
  }

  &__level {
    font-size: 0.65rem;
    color: $color-warn;
    letter-spacing: 0.15em;
    margin-top: 2px;
    @include glow-text($color-warn);
  }

  &__right { text-align: right; }
  &__left  { text-align: left; }
}

@keyframes pulse-red {
  from { box-shadow: 0 0 4px rgba($color-accent, 0.5); }
  to   { box-shadow: 0 0 14px rgba($color-accent, 1); }
}
</style>
