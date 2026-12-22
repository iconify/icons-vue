<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hgu2dyeok"/><path class="qrdb3qbxt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-warning-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.hgu2dyeok {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18 10H6a3 3 0 1 1 0-6h12a3 3 0 1 1 0 6m-4 5v5H6a3 3 0 1 1 0-6h8.12a4 4 0 0 0-.12 1");
}

.qrdb3qbxt {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h6a3 3 0 1 1 0 6H6a3 3 0 1 1 0-6zm2 16H6a3 3 0 1 1 0-6h8M7 7zm0 10zm11-2v3m0 3h.01");
}

</style>
