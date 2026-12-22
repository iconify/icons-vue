<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="n-2brzbke"/><path class="xm1uzkalr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ruler-measure-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.n-2brzbke {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 12h18v8H3Z");
}

.xm1uzkalr {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 12h18v8H3Zm3 0v3m4-3v2m4-2v2m4-2v3M3 4v4m0-2h18m0-2v4");
}

</style>
