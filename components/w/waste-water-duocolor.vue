<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="d3982nsym"/><path class="h3c8oufci"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:waste-water-duocolor" /></template>
<style>
.d3982nsym {
  stroke-opacity: 0.4;
  d: path("M4 21c2 0 2-2 4-2s2 2 4 2s2-2 4-2s2 2 4 2");
}

.h3c8oufci {
  d: path("M3 5h14a2 2 0 0 1 2 2v6h-6v-3a1 1 0 0 0-1-1H3zm0-2v8m8 2h10");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
