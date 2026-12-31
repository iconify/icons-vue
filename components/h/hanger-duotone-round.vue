<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="dwv3i-bnj"/><path class="j0j3m6sxk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hanger-duotone-round" /></template>
<style>
.dwv3i-bnj {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18.888 14.134A3 3 0 0 1 18 20H6a3 3 0 0 1-.888-5.866L12 12Z");
}

.ft5dv1b6b {
  fill: none;
}

.j0j3m6sxk {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m12 12l6.888 2.134A3 3 0 0 1 18 20H6a3 3 0 0 1-.888-5.866ZM9 7a3 3 0 0 1 6 0c0 2.5-3 2.5-3 5");
}

</style>
