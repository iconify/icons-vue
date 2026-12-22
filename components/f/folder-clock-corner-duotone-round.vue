<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="q6gy16fvp"/><path class="d4__14bwp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-clock-corner-duotone-round" /></template>
<style>
.d4__14bwp {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10.063 20H7a4 4 0 0 1-4-4V6a2 2 0 0 1 2-2h5l2 2h5a4 4 0 0 1 4 4v.253M14 18a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4-1v1h1");
}

.ft5dv1b6b {
  fill: none;
}

.q6gy16fvp {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M17 6a4 4 0 0 1 4 4v.253h-.975A8.01 8.01 0 0 0 10.247 20H7a4 4 0 0 1-4-4V6a2 2 0 0 1 2-2h5l2 2Z");
}

</style>
