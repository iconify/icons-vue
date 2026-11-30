<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="tmpvodbri"/><path class="hw4a_v2yp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:line-triangle-left-horizontal-duotone" /></template>
<style>
.hw4a_v2yp {
  d: path("M12 12L22 12");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.tmpvodbri {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7.8942 8.2117L11.8942 10.211C12.6301 10.5789 13 11.299 13 12C13 12.701 12.6301 13.4211 11.8942 13.789L3.8942 17.7877C3.2301 18.1196 2.5007 18.0413 1.9484 17.6999C1.3961 17.3585 1 16.7411 1 15.9987L1 8.0013C1 7.2589 1.3961 6.6415 1.9484 6.3001C2.5007 5.9587 3.2301 5.8804 3.8942 6.2123Z");
  stroke: none;
}

</style>
