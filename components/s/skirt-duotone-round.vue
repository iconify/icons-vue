<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fmqnv-iwx"/><path class="xt2d9hb3y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:skirt-duotone-round" /></template>
<style>
.fmqnv-iwx {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m17 8l2.735 8.205A2.884 2.884 0 0 1 17 20H7a2.882 2.882 0 0 1-2.735-3.795L7 8V6a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2Z");
}

.ft5dv1b6b {
  fill: none;
}

.xt2d9hb3y {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m17 8l2.735 8.205A2.883 2.883 0 0 1 17 20H7a2.883 2.883 0 0 1-2.735-3.795L7 8m3 0L9 20m5-12l1 12M7 8V6a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v2M7 8h10");
}

</style>
