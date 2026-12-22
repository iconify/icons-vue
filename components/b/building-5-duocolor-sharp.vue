<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="g6odxsb0z"/><path class="a2jw0_b1z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-5-duocolor-sharp" /></template>
<style>
.a2jw0_b1z {
  d: path("M3 21h18M5 21V3h14v18");
}

.g6odxsb0z {
  stroke-opacity: 0.4;
  d: path("M9 8h1m4 0h1m-6 4h1m4 0h1m-6 4h1m4 0h1");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
