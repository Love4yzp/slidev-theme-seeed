<script setup>
// section.vue — Chapter break / transition / statement slide
// CSS class: .slidev-layout.section (styles in layout.css)
// Shows: centered content, h1 gets green underline via CSS ::after
// Logo top-right handled by global-top.vue
// Footer visible (handled by global-bottom.vue)
</script>

<template>
  <div class="slidev-layout section">
    <div style="max-width: 80%; text-align: center;">
      <slot />
    </div>
  </div>
</template>
