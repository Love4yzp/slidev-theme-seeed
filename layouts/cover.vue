<script setup>
// cover.vue — Seeed branded cover/title slide
// CSS class: .slidev-layout.cover (styles in layout.css)
// Shows: large title (h1), subtitle (p), optional bg image bottom-right
// Logo top-right handled by global-top.vue
// Footer hidden on cover (handled by global-bottom.vue)

const props = defineProps({
  // Optional background image URL (set via frontmatter: image: ./assets/cover-bg.png)
  image: {
    type: String,
    default: null,
  },
  // CSS class(es) applied to the background image element
  imageClass: {
    type: String,
    default: 'absolute bottom-0 right-0 w-3/5 h-auto object-contain',
  },
})
</script>

<template>
  <div class="slidev-layout cover">
    <!-- Optional background image — decorative, positioned bottom-right -->
    <img
      v-if="image"
      :src="image"
      :class="imageClass"
      alt=""
      aria-hidden="true"
      style="pointer-events: none; z-index: 0;"
    />

    <!-- Content area: h1, p (subtitle), SeeedBadge, etc. -->
    <div style="position: relative; z-index: 1; max-width: 65%;">
      <slot />
    </div>
  </div>
</template>
