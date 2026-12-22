<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="h7-t2qbtf"/><path class="s6gos9gco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lock-plus-corner-duocolor-round" /></template>
<style>
.h7-t2qbtf {
  stroke-opacity: 0.4;
  d: path("M15 18h6m-3-3v6");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.s6gos9gco {
  d: path("M11.535 21H8a4 4 0 0 1-4-4v-4a4 4 0 0 1 4-4h8c1.19 0 2.258.519 3 1.343M8 9V7a4 4 0 0 1 8 0v2");
}

</style>
