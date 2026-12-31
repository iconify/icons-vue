<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="e8tx7gb8f"/><path class="ef1_6_uae"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:trademark-duocolor-sharp" /></template>
<style>
.e8tx7gb8f {
  stroke-opacity: 0.4;
  d: path("M13 16V8l4 4l4-4v8");
}

.ef1_6_uae {
  d: path("M3 8h6M6 8v8");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
