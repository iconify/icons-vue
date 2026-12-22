<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="om-f0bg5c"/><path class="z79ecuvvl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:waste-water-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.om-f0bg5c {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 5h14a2 2 0 0 1 2 2v6h-6v-3a1 1 0 0 0-1-1H3Z");
}

.z79ecuvvl {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 5h14a2 2 0 0 1 2 2v6h-6v-3a1 1 0 0 0-1-1H3zm0-2v8m8 2h10M4 21c2 0 2-2 4-2s2 2 4 2s2-2 4-2s2 2 4 2");
}

</style>
