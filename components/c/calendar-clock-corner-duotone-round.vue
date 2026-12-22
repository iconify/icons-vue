<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="uk4gd1b_l"/><path class="d32ecacnl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-clock-corner-duotone-round" /></template>
<style>
.d32ecacnl {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10.25 21H8a4 4 0 0 1-4-4V9a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4v.02M4 9h16M8 3v2m8-2v2m-2 13a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4-1v1h1");
}

.ft5dv1b6b {
  fill: none;
}

.uk4gd1b_l {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 9v.02l-1 .005l-3.664 1.425a8.006 8.006 0 0 0-5.086 9.564V21H8a4 4 0 0 1-4-4V9a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4");
}

</style>
