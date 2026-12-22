<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="absvjcp1w"/><path class="xi92zqbtu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:solar-panel-sun-duocolor-sharp" /></template>
<style>
.absvjcp1w {
  stroke-opacity: 0.4;
  d: path("M5 17h14m-9-4l-1 8m5-8l1 8m2-18h2m-3.464 3.536L16.95 7.95M8.464 6.536L7.05 7.95M7 3H5m7 5v1");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.xi92zqbtu {
  d: path("M6 13h12l2 8H4Zm8-10a2 2 0 1 1-4 0");
}

</style>
