<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d60dbgbma"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-burndown-duotone-round" /></template>
<style>
.d60dbgbma {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 7h2.868a2 2 0 0 1 1.715.971l1.834 3.058a2 2 0 0 0 1.715.971h.632a2 2 0 0 1 1.789 1.106L21 20M3 4v12a4 4 0 0 0 4 4h14");
}

</style>
