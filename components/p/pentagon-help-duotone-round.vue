<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="c_-vmgv1b"/><path class="c5rc2vbzr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pentagon-help-duotone-round" /></template>
<style>
.c_-vmgv1b {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M8.845 21a4 4 0 0 1-3.859-2.947l-1.684-6.17a4 4 0 0 1 1.404-4.21L9.544 3.91a4 4 0 0 1 4.912 0l4.838 3.763a4 4 0 0 1 1.404 4.21l-1.684 6.17A4 4 0 0 1 15.155 21Z");
}

.c5rc2vbzr {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 21H8.845a4 4 0 0 1-3.86-2.947l-1.683-6.17a4 4 0 0 1 1.404-4.21L9.544 3.91a4 4 0 0 1 4.912 0l4.838 3.763a4 4 0 0 1 1.404 4.21l-1.684 6.17A4 4 0 0 1 15.155 21zm-2-9a2 2 0 1 1 2 2m0 3h.01");
}

.ft5dv1b6b {
  fill: none;
}

</style>
