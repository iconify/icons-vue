<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="kdi52gb4g"/><path class="gkfjxjo-m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-sun-rain-duocolor-sharp" /></template>
<style>
.gkfjxjo-m {
  d: path("M5.667 16a2.667 2.667 0 0 1 0-5.333C7 6.667 13 7.333 13 12a2 2 0 1 1 0 4Z");
}

.kdi52gb4g {
  stroke-opacity: 0.4;
  d: path("M14.219 7.159a2 2 0 0 1 2.244 3.205M15 4V3m3.536 2.464l.707-.707M20 9h1M7 19l-1 2m5-2l-1 2");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
