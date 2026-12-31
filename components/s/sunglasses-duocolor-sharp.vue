<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="hgeqxrbrs"/><path class="yqwsatbqy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sunglasses-duocolor-sharp" /></template>
<style>
.hgeqxrbrs {
  stroke-opacity: 0.4;
  d: path("M4 9h16M4 10h16");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.yqwsatbqy {
  d: path("M3 8h8l-2 8H4zm18 0h-8l2 8h5zM11 8h2");
}

</style>
