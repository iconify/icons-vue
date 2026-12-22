<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="wlajalswo"/><path class="yz0nb9bqz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-minus-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.wlajalswo {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18 11a3.98 3.98 0 0 1 2.982 1.334l-.738.666H15a3.997 3.997 0 0 0-3.874 5.018V19H7A5 5 0 0 1 7 9c2-7 11-6 11 2");
}

.yz0nb9bqz {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.126 19H7A5 5 0 0 1 7 9c2-7 11-6 11 2c1.185 0 2.25.515 2.982 1.334M15 17h6");
}

</style>
