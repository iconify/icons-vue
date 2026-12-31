<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="pnmr2mb2x"/><path class="fj6vuse5m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-sun-rain-duotone-round" /></template>
<style>
.fj6vuse5m {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5.667 16a2.667 2.667 0 0 1 0-5.333C7 6.667 13 7.333 13 12a2 2 0 1 1 0 4Zm8.552-8.841a2 2 0 0 1 2.244 3.205M15 4V3m3.536 2.464l.707-.707M20 9h1M7 19l-1 2m5-2l-1 2");
}

.ft5dv1b6b {
  fill: none;
}

.pnmr2mb2x {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M5.667 16a2.668 2.668 0 0 1-2.31-4a2.67 2.67 0 0 1 2.31-1.333C7 6.667 13 7.333 13 12a2 2 0 1 1 0 4Z");
}

</style>
