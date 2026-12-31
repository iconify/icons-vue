<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="lbdskg9qg"/><path class="s20i-93sd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bucket-duocolor-sharp" /></template>
<style>
.lbdskg9qg {
  stroke-opacity: 0.4;
  d: path("M5 10a7 7 0 0 1 14 0");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.s20i-93sd {
  d: path("M5 10h14l-2 11H7zm-2 0h18");
}

</style>
