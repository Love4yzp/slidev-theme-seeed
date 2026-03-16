<script setup>
// global-top.vue — Seeed logo in top-right corner
// Only shown on: cover and section layouts
// Other layouts render their own logo in the header row
</script>

<template>
  <div
    v-if="$nav.currentLayout === 'cover' || $nav.currentLayout === 'section'"
    class="absolute"
    style="top: 1.75rem; right: 2rem; z-index: 10;"
  >
    <img
      src="/logo-seeed.svg"
      alt="Seeed Studio"
      style="height: 1.75rem;"
    />
  </div>
</template>