<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="zw9998bbz"/><path class="oyujhu8-z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-warning-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.oyujhu8-z {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 20H7a4 4 0 0 1-4-4V6a2 2 0 0 1 2-2h5l2 2h5a4 4 0 0 1 4 4v1.535M18 15v3m0 3h.01");
}

.zw9998bbz {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M17 6a4 4 0 0 1 4 4v1.535h-1A4 4 0 0 0 14 15v5H7a4 4 0 0 1-4-4V6a2 2 0 0 1 2-2h5l2 2Z");
}

</style>
