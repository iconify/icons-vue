<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="qxb1eforw"/><path class="ah21yob7l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:university-duocolor-round" /></template>
<style>
.ah21yob7l {
  d: path("m20 6l-7.298 2.737a2 2 0 0 1-1.404 0L4 6l7.298-2.737a2 2 0 0 1 1.404 0zM3 21h18M20 6v3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.qxb1eforw {
  stroke-opacity: 0.4;
  d: path("M6 12v5m4-5v5m4-5v5m4-5v5");
}

</style>
