<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="a9fuslb6r"/><path class="k80b3hc3s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-lock-corner-duotone-sharp" /></template>
<style>
.a9fuslb6r {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 10H3V4h18ZM11 20H3v-6h8.537v.986A4 4 0 0 0 11 17Z");
}

.ft5dv1b6b {
  fill: none;
}

.k80b3hc3s {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 4h18v6H3zm8 16H3v-6h8.537M7 7zm0 10zm8 0h6v4h-6Zm1 0v-1a2 2 0 1 1 4 0v1");
}

</style>
