<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="uttyj_yxy"/><path class="y5cfng11g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:transmission-tower-duocolor-round" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.uttyj_yxy {
  stroke-opacity: 0.4;
  d: path("m9 12l3 6l3-6m-8 6h10");
}

.y5cfng11g {
  d: path("M6 21L9.795 9.616A4 4 0 0 0 10 8.35V6.414c0-.905.36-1.774 1-2.414a1.414 1.414 0 0 1 2 0c.64.64 1 1.509 1 2.414v1.937a4 4 0 0 0 .205 1.265L18 21M4 13a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4");
}

</style>
