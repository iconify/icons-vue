<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="a8tf071ib"/><path class="p-39e2c0q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:file-py" /></template>
<style>
.a8tf071ib {
  d: path("M4 11V6C4 3.79086 5.79086 2 8 2H14L20 8V11M14 2V5C14 6.65685 15.3431 8 17 8H20");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.p-39e2c0q {
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
  d: path("M5.75 22.25L5.75 15.25L8.22 15.25C9.3411 15.25 10.25 16.1589 10.25 17.28C10.25 18.4011 9.3411 19.31 8.22 19.31L5.75 19.31M13.75 15.25L16 18.75L18.25 15.25M16 18.75L16 22.25");
}

</style>
