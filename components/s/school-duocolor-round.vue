<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ltbozbc2i"/><path class="o87hg2l0s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:school-duocolor-round" /></template>
<style>
.ltbozbc2i {
  stroke-opacity: 0.4;
  d: path("M10 10a2 2 0 1 0 4 0a2 2 0 0 0-4 0m0 11v-3a2 2 0 1 1 4 0v3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.o87hg2l0s {
  d: path("m4 7l6-3a4.47 4.47 0 0 1 4 0l6 3M6 6v5c-1.874 1.25-3 2.75-3 4v2a4 4 0 0 0 4 4h10a4 4 0 0 0 4-4v-2c0-1.25-1.126-2.75-3-4V6");
}

</style>
