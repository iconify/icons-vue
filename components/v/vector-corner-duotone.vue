<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="cggccyc7v"/><path class="pfwu30b7f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-corner-duotone" /></template>
<style>
.cggccyc7v {
  stroke-opacity: 0.4;
  d: path("M9 10L2 19M15 10L22 19");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.pfwu30b7f {
  fill: currentColor;
  d: path("M10 4L14 4C15.1046 4 16 4.8954 16 6L16 10C16 11.1046 15.1046 12 14 12L10 12C8.8954 12 8 11.1046 8 10L8 6C8 4.8954 8.8954 4 10 4Z");
  stroke: none;
}

</style>
