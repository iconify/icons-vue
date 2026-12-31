<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="f406m670x"/><path class="g3at1zb1k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bread-duotone-round" /></template>
<style>
.f406m670x {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M5 11a3.25 3.25 0 0 1-2-3a3 3 0 0 1 3-3h12a3 3 0 0 1 3 3a3.25 3.25 0 0 1-2 3v6a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2Z");
}

.ft5dv1b6b {
  fill: none;
}

.g3at1zb1k {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 11a3.25 3.25 0 0 1-2-3a3 3 0 0 1 3-3h7a3 3 0 0 1 3 3a3.25 3.25 0 0 1-2 3v8H7a2 2 0 0 1-2-2zm8-6h5a3 3 0 0 1 3 3a3.25 3.25 0 0 1-2 3v6a2 2 0 0 1-2 2h-3");
}

</style>
