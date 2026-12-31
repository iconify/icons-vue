<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgkaxfbmp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:steak-sharp" /></template>
<style>
.cgkaxfbmp {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3c5 0 8 2 8 6s-3 4.5-6 6s-5 2-8 2c-2.5 0-4-1-4-3c0-2.5 2-3 2-5c0-4 3-6 8-6m-1 6a2 2 0 1 0 4 0a2 2 0 0 0-4 0m-9 5v3c0 2.5 1.5 4 4 4c3 0 5-.5 8-2s6-2 6-6V9");
}

</style>
