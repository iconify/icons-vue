<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="qt-8xsbuu"/><path class="aicuxpbtl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-search-corner-duotone-round" /></template>
<style>
.aicuxpbtl {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h6a3 3 0 1 1 0 6H6a3 3 0 1 1 0-6zm-.755 16H6a3 3 0 1 1 0-6h5.865M7 7zm0 10zm13 3a2.828 2.828 0 1 1-4-4a2.828 2.828 0 0 1 4 4m0 0l2 2");
}

.ft5dv1b6b {
  fill: none;
}

.qt-8xsbuu {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18 10H6a3 3 0 1 1 0-6h12a3 3 0 1 1 0 6m-6 4.725a6.84 6.84 0 0 0-.755 4.318V20H6a3 3 0 1 1 0-6h6Z");
}

</style>
