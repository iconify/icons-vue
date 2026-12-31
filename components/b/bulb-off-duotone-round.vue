<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="b4-ns-b8k"/><path class="scz66myxj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bulb-off-duotone-round" /></template>
<style>
.b4-ns-b8k {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M10.257 3.257A6 6 0 0 1 18 9c0 .559-.156 1.107-.388 1.612ZM15 15v1a2.003 2.003 0 0 1-2 2h-2a2.003 2.003 0 0 1-2-2v-1c0-1.5-3-3.5-3-6a6 6 0 0 1 .876-3.124l8.342 8.342c-.121.243-.218.507-.218.782");
}

.ft5dv1b6b {
  fill: none;
}

.scz66myxj {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M15.218 14.218c-.137.274-.218.535-.218.782v1a2 2 0 0 1-2 2h-2a2 2 0 0 1-2-2v-1c0-1.5-3-3.5-3-6c0-1.144.32-2.214.876-3.124m3.381-2.619A6 6 0 0 1 18 9c0 .563-.152 1.1-.388 1.612M9 21h6M3 2l19 19");
}

</style>
