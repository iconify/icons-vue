<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cxj628y0i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:transmission-tower-duotone" /></template>
<style>
.cxj628y0i {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 21L9.897 9.308A2 2 0 0 0 10 8.675V5.828a2 2 0 0 1 .586-1.414L11 4a1.414 1.414 0 0 1 2 0l.414.414A2 2 0 0 1 14 5.828v2.847a2 2 0 0 0 .103.633L18 21M4 12v-1a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v1M9 12l3 6l3-6m-8 6h10");
}

</style>
