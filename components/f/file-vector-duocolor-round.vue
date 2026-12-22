<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="wqm3h19wa"/><path class="k_rth9bou"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-vector-duocolor-round" /></template>
<style>
.k_rth9bou {
  d: path("M5 10V7a4 4 0 0 1 4-4h4m6 6v1m-6-7l6 6m-6-6v4a2 2 0 0 0 2 2h4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.wqm3h19wa {
  stroke-opacity: 0.4;
  d: path("M10 14a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v2a1 1 0 0 1-1 1h-2a1 1 0 0 1-1-1Zm-6 6a1 1 0 1 1 2 0a1 1 0 0 1-2 0m14 0a1 1 0 1 1 2 0a1 1 0 0 1-2 0M4 15h6m4 0h6M5 20c0-3 2-5 5-5m9 5c0-3-2-5-5-5");
}

</style>
