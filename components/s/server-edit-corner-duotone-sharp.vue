<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="o_opp-06i"/><path class="t89gxibob"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-edit-corner-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.o_opp-06i {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 4v6H3V4Zm-9.832 11.168A4 4 0 0 0 10 18v2H3v-6h8.344v1ZM14 18l4-4l3 3l-4 4h-3Z");
}

.t89gxibob {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 4h18v6H3zm7 16H3v-6h8.344M7 7zm0 10zm7 4v-3l4-4l3 3l-4 4Z");
}

</style>
