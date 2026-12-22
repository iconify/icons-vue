<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="zwnonhbfz"/><path class="ei00_-qdt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-lock-corner-duotone-sharp" /></template>
<style>
.ei00_-qdt {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 21H4V10l8-7l7.141 6.249M15 17h6v4h-6Zm1 0v-1a2 2 0 1 1 4 0v1");
}

.ft5dv1b6b {
  fill: none;
}

.zwnonhbfz {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18.483 10h-.224a6.01 6.01 0 0 0-5.852 3.81a1 1 0 0 1-.227.346A4 4 0 0 0 11 17v4H4V10l8-7l7.141 6.249Z");
}

</style>
