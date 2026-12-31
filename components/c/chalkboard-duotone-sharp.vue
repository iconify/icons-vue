<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="z809gibqr"/><path class="lk4_2xb_k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chalkboard-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.lk4_2xb_k {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 17H3V3h18v7M7 12c1-3 2-4 3-4c2 0 0 4 2 4c1 0 1-1 2-2m0 9l5-5l2 2l-5 5Z");
}

.z809gibqr {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 3v7.127h-.975a4 4 0 0 0-3.857 1.041l-5 5a4 4 0 0 0-.633.82V16h-.408v1H3V3Zm-2 11l2 2l-5 5l-2-2Z");
}

</style>
