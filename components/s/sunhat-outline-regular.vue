<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="g597t8mkr"/><path class="h_z6hlt9w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:sunhat-outline-regular" /></template>
<style>
.g597t8mkr {
  d: path("M7 16v-5a5 5 0 0 1 10 0v5");
}

.h_z6hlt9w {
  d: path("M2 15c3 3 17 3 20 0");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
