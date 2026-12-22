<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fu-c__bei"/><path class="pec155blx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:gauge-high-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.fu-c__bei {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M6 19A8.485 8.485 0 0 1 6 7a8.485 8.485 0 0 1 12 0a8.485 8.485 0 0 1 0 12Z");
}

.pec155blx {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 19a8.485 8.485 0 1 1 12 0m-6-6l3 3");
}

</style>
