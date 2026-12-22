<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="m7yy5ybkk"/><path class="afsj--b_k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agents-duocolor-sharp" /></template>
<style>
.afsj--b_k {
  d: path("M3 11h10v10H3Zm5 0V9");
}

.m7yy5ybkk {
  stroke-opacity: 0.4;
  d: path("M6 15v2m4-2v2M8 3c0 1 2 3 3 3c-1 0-3 2-3 3c0-1-2-3-3-3c1 0 3-2 3-3m9 8h4v10h-4m1-10V9m0 6v2m0-14c0 1 2 3 3 3c-1 0-3 2-3 3c0-1-2-3-3-3c1 0 3-2 3-3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
