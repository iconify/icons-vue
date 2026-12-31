<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="mvo2fdcpb"/><path class="unwgs4_kz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:battery-warning-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.mvo2fdcpb {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M6 7h9a3 3 0 0 1 3 3v4a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3v-4a3 3 0 0 1 3-3");
}

.unwgs4_kz {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 7H6a3 3 0 0 0-3 3v4a3 3 0 0 0 3 3h1m8-10a3 3 0 0 1 3 3v4a3 3 0 0 1-3 3m6-7v4M11 7v6m0 4h.01");
}

</style>
