<template>
  <footer class="deck-progress" aria-label="Slide progress">
    <div class="deck-progress__meta">
      <span>{{ $nav.currentPage }} / {{ $nav.total }}</span>
    </div>
    <div class="deck-progress__track">
      <div
        class="deck-progress__bar"
        :style="{ width: `${($nav.currentPage / $nav.total) * 100}%` }"
      />
    </div>
  </footer>
</template>

<style scoped>
.deck-progress {
  position: absolute;
  left: 2rem;
  right: 2rem;
  bottom: 1.05rem;
  z-index: 20;
  pointer-events: none;
  color: currentColor;
  opacity: 0.62;
}

.deck-progress__meta {
  display: flex;
  justify-content: flex-end;
  font-size: 0.72rem;
  line-height: 1;
  margin-bottom: 0.4rem;
  font-variant-numeric: tabular-nums;
}

.deck-progress__track {
  width: 100%;
  height: 3px;
  border-radius: 999px;
  background: currentColor;
  opacity: 0.22;
  overflow: hidden;
}

.deck-progress__bar {
  height: 100%;
  border-radius: inherit;
  background: currentColor;
  opacity: 0.95;
  transition: width 180ms ease;
}
</style>
