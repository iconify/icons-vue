<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="w73q5yb8u"/><path class="hduj_mb4d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:alarm-plus-duocolor-sharp" /></template>
<style>
.hduj_mb4d {
  d: path("M4 13a8 8 0 1 0 16 0a8 8 0 0 0-16 0M3 6l3-3m12 0l3 3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.w73q5yb8u {
  stroke-opacity: 0.4;
  d: path("M8 13h8m-4-4v8");
}

</style>
