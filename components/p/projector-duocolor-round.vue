<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="h9-vlrb7w"/><path class="l7y0d5beq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:projector-duocolor-round" /></template>
<style>
.h9-vlrb7w {
  stroke-opacity: 0.4;
  d: path("M10 8a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4 0h.01");
}

.l7y0d5beq {
  d: path("M18 8a3 3 0 0 1 3 3v3a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4v-2a4 4 0 0 1 4-4h3m-3 4v2m0 4l-1 2m11-2l1 2");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
