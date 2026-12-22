<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="dpmzz0b0c"/><path class="a8w_2quuq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tent-tree-duotone-round" /></template>
<style>
.a8w_2quuq {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m3 21l7-14m3 14L6 7M3 21h18M20 8l.717 5.02A1.735 1.735 0 0 1 19 15h-2a1.735 1.735 0 0 1-1.717-1.98L16 8a.566.566 0 0 1-.486-.857l1.457-2.428a1.2 1.2 0 0 1 2.058 0l1.456 2.428A.566.566 0 0 1 20 8m-2 7v6");
}

.dpmzz0b0c {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m20 8l.717 5.02A1.734 1.734 0 0 1 19 15h-2a1.732 1.732 0 0 1-1.717-1.98L16 8a.568.568 0 0 1-.486-.857l1.457-2.428a1.2 1.2 0 0 1 2.058 0l1.457 2.428A.568.568 0 0 1 20 8M8 11l5 10H3Z");
}

.ft5dv1b6b {
  fill: none;
}

</style>
