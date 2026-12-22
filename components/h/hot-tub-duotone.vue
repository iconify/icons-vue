<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="olt3_6bjn"/><path class="wah75mbac"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hot-tub-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.olt3_6bjn {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M4 18v-5h16v5a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2");
}

.wah75mbac {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 13h18M4 13v5a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-5M8 13v7m4-7v7m4-7v7M6 9q1.334-1.5 0-3t0-3m6 6q1.334-1.5 0-3t0-3m6 6q1.334-1.5 0-3t0-3");
}

</style>
