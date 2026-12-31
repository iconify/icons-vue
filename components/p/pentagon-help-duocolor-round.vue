<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="a2d4gor6c"/><path class="zja9p8tgv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pentagon-help-duocolor-round" /></template>
<style>
.a2d4gor6c {
  stroke-opacity: 0.4;
  d: path("M10 12a2 2 0 1 1 2 2m0 3h.01");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.zja9p8tgv {
  d: path("M12 21H8.845a4 4 0 0 1-3.86-2.947l-1.683-6.17a4 4 0 0 1 1.404-4.21L9.544 3.91a4 4 0 0 1 4.912 0l4.838 3.763a4 4 0 0 1 1.404 4.21l-1.684 6.17A4 4 0 0 1 15.155 21z");
}

</style>
