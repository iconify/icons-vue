<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="e2k27xbdz"/><path class="qjb1kfbbr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:gif-sharp" /></template>
<style>
.e2k27xbdz {
  d: path("M2 4L22 4L22 20L2 20L2 4Z");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.qjb1kfbbr {
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
  d: path("M8.4214 9.3707L8.316 9.188C8.005 8.6489 7.3706 8.3859 6.7694 8.5469C6.1682 8.7079 5.7501 9.2526 5.75 9.875L5.75 14.125C5.75 14.8844 6.3656 15.5 7.125 15.5C7.8844 15.5 8.5 14.8844 8.5 14.125L8.5 11.6M12 7.75L12 16.25M19 8.5L15.5 8.5L15.5 16.25M15.5 12L18.45 12");
}

</style>
