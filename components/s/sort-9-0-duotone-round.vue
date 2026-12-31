<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gy0r55nsu"/><path class="u5alnrb5d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sort-9-0-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.gy0r55nsu {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M17 8a2 2 0 1 1-.001-3.999A2 2 0 0 1 17 8m2 8v2a2 2 0 1 1-4 0v-2a2 2 0 1 1 4 0");
}

.u5alnrb5d {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m4 17l3 3l3-3m-3 3V4m8 2a2 2 0 1 0 4 0a2 2 0 0 0-4 0m4 0a5 5 0 0 1-2 4m-2 6a2 2 0 1 1 4 0v2a2 2 0 1 1-4 0Z");
}

</style>
