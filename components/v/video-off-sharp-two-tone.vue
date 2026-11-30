<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path clip-rule="evenodd" class="fju3pnbig"/><path class="aoapnlmfg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:video-off-sharp-two-tone" /></template>
<style>
.aoapnlmfg {
  d: path("M17 17L17 18L2 18L2 6L6 6M1.7071 1.7071L22.2929 22.2929");
}

.fju3pnbig {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  fill-rule: evenodd;
  d: path("M18 18C18 18.5523 17.5523 19 17 19L2 19C1.4477 19 1 18.5523 1 18L1 6C1 5.4477 1.4477 5 2 5L5 5ZM8.6569 5L17 5C17.5523 5 18 5.4477 18 6L18 8.3818L21.5527 6.6055C21.8626 6.4505 22.2306 6.4673 22.5254 6.6494C22.8202 6.8316 23 7.1534 23 7.5L23 16.5C23 16.8466 22.8202 17.1684 22.5254 17.3506C22.2306 17.5326 21.8626 17.5495 21.5527 17.3945L20.5501 16.8932Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
