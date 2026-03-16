<script setup>
// end.vue — Closing / thank-you slide
// CSS class: .slidev-layout.end (styles in layout.css)
// Shows: slot content (h1 + QR codes + contact) + fixed Seeed logo+slogan at bottom
// Footer shows only green bar (global-bottom.vue handles this for end layout)
</script>

<template>
  <div class="slidev-layout end">
    <!-- Main content: h1 title, contact info, QR codes -->
    <div
      style="flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; width: 100%;"
    >
      <slot />
    </div>

    <!-- Fixed Seeed branding at bottom (above footer bar) -->
    <div
      style="margin-bottom: 0.5rem; display: flex; flex-direction: column; align-items: center; gap: 0.375rem;"
    >
      <img
        src="/logo-seeed.svg"
        alt="Seeed Studio"
        style="height: 2rem;"
      />
      <p style="font-size: 0.75rem; opacity: 0.45; margin: 0; color: #003A4A; letter-spacing: 0.05em;">
        The IoT Hardware Enabler
      </p>
    </div>
  </div>
</template>