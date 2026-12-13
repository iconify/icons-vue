<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="zn02t1n3o"/><path class="rtskpi1ql"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:file-ai-sharp" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.rtskpi1ql {
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
  d: path("M7.7186 22.3685L9.7525 15.25L10.7525 15.25L12.7864 22.3685M8.5525 19.45L11.9525 19.45M16.2525 14.5L16.2525 23");
}

.zn02t1n3o {
  d: path("M4 12L4 2L14 2L20 8L20 12M14 2L14 8L20 8");
}

</style>
