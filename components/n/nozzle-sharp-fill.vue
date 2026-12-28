<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="i-alz3-gj"/><path class="jpo7_pb2a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:nozzle-sharp-fill" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.i-alz3-gj {
  fill: currentColor;
  d: path("M19.4538 10L12.7526 17.6585C12.5627 17.8755 12.2884 18 12 18C11.7116 18 11.4373 17.8755 11.2474 17.6585L4.5462 10ZM4 8L4 3C4 2.4477 4.4477 2 5 2L19 2C19.5523 2 20 2.4477 20 3L20 8Z");
  stroke: none;
}

.jpo7_pb2a {
  d: path("M2 21L22 21");
}

</style>
