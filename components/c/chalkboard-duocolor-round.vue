<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="nb36jyl8e"/><path class="ytekh_bqg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chalkboard-duocolor-round" /></template>
<style>
.nb36jyl8e {
  stroke-opacity: 0.4;
  d: path("m14 19l5-5l2 2l-5 5Z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.ytekh_bqg {
  d: path("M10 17H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v3M7 12c1-3 2-4 3-4c2 0 0 4 2 4c1 0 1-1 2-2");
}

</style>
