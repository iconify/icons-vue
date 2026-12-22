<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="v4l8xqbvq"/><path class="b6fd4x4qq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agent-clock-corner-duocolor-round" /></template>
<style>
.b6fd4x4qq {
  d: path("M10.25 21H7a4 4 0 0 1-4-4v-2a4 4 0 0 1 4-4h4c.654 0 1.271.157 1.817.435M9 11V9m-3 6v2m4-2v2M9 3c0 1 2 3 3 3c-1 0-3 2-3 3c0-1-2-3-3-3c1 0 3-2 3-3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.v4l8xqbvq {
  stroke-opacity: 0.4;
  d: path("M14 18a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4-1v1h1");
}

</style>
