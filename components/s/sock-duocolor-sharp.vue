<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="h7lfxbbpt"/><path class="hs4xa8bno"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sock-duocolor-sharp" /></template>
<style>
.h7lfxbbpt {
  stroke-opacity: 0.4;
  d: path("M5 7V3h8v4Z");
}

.hs4xa8bno {
  d: path("M13 7v2l4 4c4 4-2 10-6 6l-6-6V7");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
