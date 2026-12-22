<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ka22cyb1m"/><path class="y54aixaue"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:towel-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.ka22cyb1m {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M7 16V5h10v11a4 4 0 0 1-4 4h-2a4 4 0 0 1-4-4");
}

.y54aixaue {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 5v11a4 4 0 0 0 4 4h2a4 4 0 0 0 4-4V5M3 3v4m18-4v4M3 5h18M7 12h10M7 16h10");
}

</style>
