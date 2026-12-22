<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ivmg7kbzx"/><path class="oiixd3rhu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-user-corner-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.ivmg7kbzx {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M16.254 8.042a6.006 6.006 0 0 0-5.215 5.222l-.957 6.754A6 6 0 0 0 10 21H4V10l8-7l4.908 4.294Z");
}

.oiixd3rhu {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 21H4V10l8-7l4.908 4.294M15 14a2 2 0 1 0 4 0a2 2 0 0 0-4 0m-1 7c0-1.105 1.343-2 3-2s3 .895 3 2");
}

</style>
