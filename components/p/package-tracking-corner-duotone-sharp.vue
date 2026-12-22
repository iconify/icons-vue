<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="qefa7kmzz"/><path class="sphn53b0h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-tracking-corner-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.qefa7kmzz {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m18 4l2 4H4l2-4Zm-1 17c-1.579-1.055-2.998-3.044-3-5a3 3 0 1 1 6 0c-.002 1.956-1.421 3.945-3 5");
}

.sphn53b0h {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 8v12h6.552M4 8l2-4h12l2 4M4 8h16m-3 13c-1.5-1-3-3-3-5a3 3 0 0 1 6 0c0 2-1.5 4-3 5m0-5h.01");
}

</style>
