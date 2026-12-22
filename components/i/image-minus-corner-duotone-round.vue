<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="e0jo3xbac"/><path class="y9loj1byv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-minus-corner-duotone-round" /></template>
<style>
.e0jo3xbac {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 7v6h-6a3.998 3.998 0 0 0-2.645 7v1H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4");
}

.ft5dv1b6b {
  fill: none;
}

.y9loj1byv {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12.355 21H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v6M3 16l3-3a2.83 2.83 0 0 1 4 0l1.675 1.675M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m3 9h6");
}

</style>
