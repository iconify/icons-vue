<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="y-2snlg-e"/><path class="z1othtl7o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-return-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.y-2snlg-e {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 7v4h-4a4 4 0 0 0-2.832 1.168l-3 3A4 4 0 0 0 10 17.988v.03c-.001.331.039.661.12.982H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2");
}

.z1othtl7o {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 19H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v4M3 9h18M7 15h4m10 0v1a2 2 0 0 1-2 2h-5m3-3l-3 3l3 3");
}

</style>
