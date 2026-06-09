<template>
  <svg
    class="game-board"
    :width="boardWidth"
    :height="boardHeight"
    :viewBox="`0 0 ${boardWidth} ${boardHeight}`"
    xmlns="http://www.w3.org/2000/svg"
  >
    <!-- Background grid -->
    <defs>
      <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
        <path d="M 40 0 L 0 0 0 40" fill="none" stroke="rgba(30,45,69,0.5)" stroke-width="1"/>
      </pattern>
      <!-- Glow filters -->
      <filter id="glow-blue" x="-50%" y="-50%" width="200%" height="200%">
        <feGaussianBlur stdDeviation="3" result="blur"/>
        <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
      </filter>
      <filter id="glow-red" x="-50%" y="-50%" width="200%" height="200%">
        <feGaussianBlur stdDeviation="4" result="blur"/>
        <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
      </filter>
      <filter id="glow-orange" x="-50%" y="-50%" width="200%" height="200%">
        <feGaussianBlur stdDeviation="3" result="blur"/>
        <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
      </filter>
    </defs>

    <rect width="100%" height="100%" fill="#0a0e1a"/>
    <rect width="100%" height="100%" fill="url(#grid)"/>

    <!-- Subtle ground line -->
    <line
      :x1="0" :y1="boardHeight - 2"
      :x2="boardWidth" :y2="boardHeight - 2"
      stroke="#1e2d45" stroke-width="2"
    />

    <!-- Particles -->
    <circle
      v-for="p in particles"
      :key="p.id"
      :cx="p.x" :cy="p.y"
      :r="p.size * p.life"
      fill="#ff4757"
      :opacity="p.life"
    />

    <!-- Hazards -->
    <g v-for="h in hazards" :key="h.id">
      <!-- METEOR -->
      <g v-if="h.type === 'meteor'"
         :transform="`translate(${h.x + h.w/2}, ${h.y + h.h/2}) rotate(${h.angle})`"
         filter="url(#glow-red)">
        <!-- Glow core -->
        <circle cx="0" cy="0" r="16" fill="rgba(255,71,87,0.2)"/>
        <!-- Rock body (pixel-art octagon) -->
        <polygon
          points="0,-14 10,-10 14,0 10,10 0,14 -10,10 -14,0 -10,-10"
          fill="#c0392b"
        />
        <polygon
          points="0,-10 7,-7 10,0 7,7 0,10 -7,7 -10,0 -7,-7"
          fill="#e74c3c"
        />
        <polygon
          points="-3,-5 2,-7 6,-2 4,4 -2,5 -6,1"
          fill="#ff6b6b"
          opacity="0.7"
        />
        <!-- Trail -->
        <line x1="0" y1="-14" x2="0" y2="-26" stroke="rgba(255,165,0,0.6)" stroke-width="3" stroke-linecap="round"/>
        <line x1="-4" y1="-12" x2="-6" y2="-22" stroke="rgba(255,165,0,0.3)" stroke-width="2" stroke-linecap="round"/>
        <line x1="4" y1="-12" x2="6" y2="-22" stroke="rgba(255,165,0,0.3)" stroke-width="2" stroke-linecap="round"/>
      </g>

      <!-- LASER BOLT -->
      <g v-if="h.type === 'laser'"
         :transform="`translate(${h.x + h.w/2}, ${h.y + h.h/2})`"
         filter="url(#glow-orange)">
        <!-- Outer glow -->
        <rect x="-9" y="-22" width="18" height="44" rx="9" fill="rgba(255,165,0,0.15)"/>
        <!-- Bolt body -->
        <rect x="-5" y="-20" width="10" height="40" rx="5" fill="#f39c12"/>
        <!-- Core -->
        <rect x="-2" y="-18" width="4" height="36" rx="2" fill="#fff9e6"/>
        <!-- End flare -->
        <circle cx="0" cy="20" r="5" fill="#ffa502" opacity="0.8"/>
      </g>

      <!-- SPIKE MINE -->
      <g v-if="h.type === 'spike'"
         :transform="`translate(${h.x + h.w/2}, ${h.y + h.h/2}) rotate(${h.angle})`"
         filter="url(#glow-blue)">
        <!-- Ring -->
        <circle cx="0" cy="0" r="14" fill="rgba(0,212,255,0.1)" stroke="#00d4ff" stroke-width="1.5"/>
        <!-- Core -->
        <circle cx="0" cy="0" r="9" fill="#0a2540" stroke="#00d4ff" stroke-width="1.5"/>
        <circle cx="0" cy="0" r="5" fill="#00d4ff" opacity="0.8"/>
        <!-- Spikes -->
        <polygon points="0,-14 3,-9 -3,-9"  fill="#00d4ff"/>
        <polygon points="14,0  9,-3  9,3"   fill="#00d4ff"/>
        <polygon points="0,14  3,9  -3,9"   fill="#00d4ff"/>
        <polygon points="-14,0 -9,-3 -9,3"  fill="#00d4ff"/>
        <polygon points="10,-10 7,-4 4,-7"  fill="#00d4ff" opacity="0.6"/>
        <polygon points="10,10  7,4  4,7"   fill="#00d4ff" opacity="0.6"/>
        <polygon points="-10,10 -7,4 -4,7"  fill="#00d4ff" opacity="0.6"/>
        <polygon points="-10,-10 -7,-4 -4,-7" fill="#00d4ff" opacity="0.6"/>
      </g>
    </g>

    <!-- Player (SVG pixel character) -->
    <g :transform="`translate(${playerX}, ${playerY})`" filter="url(#glow-blue)">
      <!-- Helmet visor glow -->
      <rect x="6"  y="0"  width="28" height="4"  fill="#00d4ff" opacity="0.3" rx="2"/>

      <!-- Head -->
      <rect x="10" y="0"  width="20" height="4"  fill="#00d4ff"/>
      <rect x="8"  y="4"  width="24" height="4"  fill="#00d4ff"/>
      <!-- Visor -->
      <rect x="8"  y="8"  width="24" height="6"  fill="#0a2540" stroke="#00d4ff" stroke-width="1"/>
      <rect x="10" y="9"  width="8"  height="4"  fill="#00d4ff" opacity="0.4"/>
      <rect x="22" y="9"  width="8"  height="4"  fill="#00d4ff" opacity="0.4"/>
      <!-- Eyes glow -->
      <rect x="11" y="10" width="6"  height="3"  fill="#00d4ff"/>
      <rect x="23" y="10" width="6"  height="3"  fill="#00d4ff"/>

      <!-- Body -->
      <rect x="6"  y="14" width="28" height="14" fill="#0f3460"/>
      <rect x="8"  y="15" width="24" height="2"  fill="#1a4a7a" opacity="0.6"/>
      <!-- Chest detail -->
      <rect x="15" y="17" width="10" height="6"  fill="#00d4ff" opacity="0.2" rx="1"/>
      <rect x="17" y="19" width="6"  height="2"  fill="#00d4ff" opacity="0.5"/>

      <!-- Arms -->
      <rect x="0"  y="14" width="6"  height="10" fill="#0f3460"/>
      <rect x="34" y="14" width="6"  height="10" fill="#0f3460"/>
      <!-- Hands / weapons -->
      <rect x="0"  y="24" width="6"  height="4"  fill="#00d4ff" opacity="0.7"/>
      <rect x="34" y="24" width="6"  height="4"  fill="#00d4ff" opacity="0.7"/>

      <!-- Legs -->
      <rect x="8"  y="28" width="10" height="8"  fill="#0d2a47"/>
      <rect x="22" y="28" width="10" height="8"  fill="#0d2a47"/>

      <!-- Boots -->
      <rect x="6"  y="34" width="13" height="4"  fill="#00d4ff" opacity="0.6" rx="1"/>
      <rect x="21" y="34" width="13" height="4"  fill="#00d4ff" opacity="0.6" rx="1"/>

      <!-- Engine exhaust -->
      <rect x="10" y="36" width="4"  height="3"  fill="#ffa502" opacity="0.6"/>
      <rect x="26" y="36" width="4"  height="3"  fill="#ffa502" opacity="0.6"/>
    </g>

    <!-- Touch / mobile controls overlay hint -->
    <text x="10" y="22" fill="rgba(107,122,153,0.4)" font-size="9" font-family="monospace">← / →</text>
  </svg>
</template>

<script>
export default {
  name: 'GameBoard',
  props: {
    hazards:     { type: Array,  required: true },
    playerX:     { type: Number, required: true },
    playerY:     { type: Number, required: true },
    boardWidth:  { type: Number, required: true },
    boardHeight: { type: Number, required: true },
    particles:   { type: Array,  required: true },
  }
}
</script>

<style lang="scss">
@use '../assets/main.scss' as *;

.game-board {
  display: block;
  border: 2px solid $color-border;
  border-top: none;
  border-radius: 0 0 $radius-sm $radius-sm;
  @include glow($color-border, 6px);
  background: $color-bg;
}
</style>
