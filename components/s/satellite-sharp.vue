<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g1w1sbyev"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:satellite-sharp" /></template>
<style>
.g1w1sbyev {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m8.5 12l3.5 3.5l3.5-3.5L12 8.5zm5 6.5L16 21l5-5l-2.5-2.5zM3 8l2.5 2.5l5-5L8 3zm10.75 5.75L16 16m-5.75-5.75L8 8m2.25 5.75L8.5 15.5M10 21a7 7 0 0 1-7-7");
}

</style>
