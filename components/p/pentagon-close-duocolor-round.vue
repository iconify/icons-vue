<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="zw4fk4mhq"/><path class="zja9p8tgv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pentagon-close-duocolor-round" /></template>
<style>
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

.zw4fk4mhq {
  stroke-opacity: 0.4;
  d: path("m10 11l4 4m0-4l-4 4");
}

</style>
