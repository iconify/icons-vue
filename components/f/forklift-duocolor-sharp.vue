<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="yv8dnhxfi"/><path class="r89vpac8b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:forklift-duocolor-sharp" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.r89vpac8b {
  d: path("M3 18v-7h11v7m-7 0h3m-4-7V4h4l4 7");
}

.yv8dnhxfi {
  stroke-opacity: 0.4;
  d: path("M3 18a2 2 0 1 0 4 0a2 2 0 0 0-4 0m7 0a2 2 0 1 0 4 0a2 2 0 0 0-4 0m8-14v16h3m-7-9h4");
}

</style>
