<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="z0yry-bkc"/><path class="d7vgsdb9c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-corner-sharp-duotone" /></template>
<style>
.d7vgsdb9c {
  fill: currentColor;
  d: path("M9 4L15 4C15.5523 4 16 4.4477 16 5L16 11C16 11.5523 15.5523 12 15 12L9 12C8.4477 12 8 11.5523 8 11L8 5C8 4.4477 8.4477 4 9 4Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.z0yry-bkc {
  stroke-opacity: 0.4;
  d: path("M9 10L1.7933 19.3912M15 10L22.2067 19.3912");
}

</style>
