<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ew5qh0bpp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:text-to-speech-sharp" /></template>
<style>
.ew5qh0bpp {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 5L2 2L8 2L8 5M5 2L5 10M2.5 9L7.5 9M11 5L22 5L22 22L5 22L5 12M9.5 13.5L9.5 16.5M13.5 8.5L13.5 18.5M17.5 10.5L17.5 16.5");
}

</style>
