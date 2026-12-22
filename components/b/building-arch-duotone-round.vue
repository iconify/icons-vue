<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="pnk-9qhqp"/><path class="hw5kf0g4x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-arch-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.hw5kf0g4x {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 21h18M4 21V9a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4v12M8 21v-6a4 4 0 1 1 8 0v6");
}

.pnk-9qhqp {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M4 21V9a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4v12Z");
}

</style>
