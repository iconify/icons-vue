<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="pwbyybcmm"/><path class="jojpoe_gn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lake-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.jojpoe_gn {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m3 9l6-6l4 4l3-3l5 5zm1 6c2 0 2-2 4-2s2 2 4 2s2-2 4-2s2 2 4 2M4 21c2 0 2-2 4-2s2 2 4 2s2-2 4-2s2 2 4 2");
}

.pwbyybcmm {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m3 9l6-6l4 4l3-3l5 5Z");
}

</style>
