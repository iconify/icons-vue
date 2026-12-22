<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zjhqy5b1a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-warning-corner-round" /></template>
<style>
.zjhqy5b1a {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13.275 18.238A19.4 19.4 0 0 1 10 21c-3-2-7-6-7-11a7 7 0 1 1 14 0q0 .458-.044.904M8 9a2 2 0 1 0 3.999.001A2 2 0 0 0 8 9m10 6v3m0 3h.01");
}

</style>
