<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="e-6c7yeqw"/><path class="d1zqiohae"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:car-roof-tent-duocolor-sharp" /></template>
<style>
.d1zqiohae {
  d: path("M5 18a2 2 0 1 0 4 0a2 2 0 0 0-4 0m10 0a2 2 0 1 0 4 0a2 2 0 0 0-4 0M4 9l6-6M7 3l6 6");
}

.e-6c7yeqw {
  stroke-opacity: 0.4;
  d: path("M5 18H3V9h11l4 4h3v5h-2M9 18h6M3 13h15M9 9v4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
