<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="pq-8yz1yb"/><path class="c8-nm9brm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:skateboard-duotone-round" /></template>
<style>
.c8-nm9brm {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m3 9l1.992 1.328a4 4 0 0 0 2.22.672h9.577a4 4 0 0 0 2.219-.672L21 9M6 14a2 2 0 1 0 4 0a2 2 0 0 0-4 0m8 0a2 2 0 1 0 4 0a2 2 0 0 0-4 0");
}

.ft5dv1b6b {
  fill: none;
}

.pq-8yz1yb {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M8 16a2 2 0 1 1-.001-3.999A2 2 0 0 1 8 16m8 0a2 2 0 1 1-.001-3.999A2 2 0 0 1 16 16");
}

</style>
