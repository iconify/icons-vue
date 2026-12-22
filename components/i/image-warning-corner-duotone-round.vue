<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="tql9p1b6d"/><path class="w0acmms_w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-warning-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.tql9p1b6d {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 7v4.535h-1A4 4 0 0 0 14 15v6H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4");
}

.w0acmms_w {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 21H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v4.535M3 16l3-3a2.83 2.83 0 0 1 4 0l2 2a1.41 1.41 0 0 0 1.587.287M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m6 7v3m0 3h.01");
}

</style>
