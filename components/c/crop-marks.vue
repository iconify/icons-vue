<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ie3pekbsv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:crop-marks" /></template>
<style>
.ie3pekbsv {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 8C7 7.4477 7.4477 7 8 7L16 7C16.5523 7 17 7.4477 17 8L17 16C17 16.5523 16.5523 17 16 17L8 17C7.4477 17 7 16.5523 7 16L7 8ZM7 2L7 3M7 21L7 22M2 7L3 7M21 7L22 7M17 2L17 3M17 21L17 22M2 17L3 17M21 17L22 17");
}

</style>
