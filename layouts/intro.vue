<script setup>

</script>

<template>
  <div class="slidev-layout intro h-full">
    <div v-if="$slidev.themeConfigs.seeedLogo===true">
      <img src="/logo-seeed.svg" alt="Seeed Logo" class="absolute w-32 top-12 left-12 dark:hidden" />
    </div>
    <slot />
  </div>
</template>