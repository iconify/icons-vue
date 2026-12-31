<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ut2m7lbnw"/><path class="zuzaxxb8o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shoe-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.ut2m7lbnw {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 15V7c2.336 2.334 4.298 1.55 6-1l6 5c3.5.5 6 1.5 6 4a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3");
}

.zuzaxxb8o {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 14V7c2 2 4 2 6-1l6 5c3.5.5 6 1.5 6 4M11 8l-2 2m5 1l-2 2m9 2a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3v-1");
}

</style>
