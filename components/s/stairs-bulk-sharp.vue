<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u5x7u5bma"/><path class="pf1osj3qd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:stairs-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.pf1osj3qd {
  d: path("M2 17a1 1 0 0 1 1-1h3v-3a1 1 0 0 1 1-1h3V9a1 1 0 0 1 1-1h3V5a1 1 0 0 1 1-1h6a1 1 0 0 1 1 1v16a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Zm2 3h16V6h-4v3a1 1 0 0 1-1 1h-3v3a1 1 0 0 1-1 1H8v3a1 1 0 0 1-1 1H4Z");
}

.u5x7u5bma {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 17a1 1 0 0 1 1-1h3v-3a1 1 0 0 1 1-1h3V9a1 1 0 0 1 1-1h3V5a1 1 0 0 1 1-1h6a1 1 0 0 1 1 1v16a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Z");
}

</style>
