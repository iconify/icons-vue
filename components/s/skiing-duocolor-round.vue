<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pjc7nwbke"/><path class="j07v9kmbs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:skiing-duocolor-round" /></template>
<style>
.j07v9kmbs {
  d: path("m12 9l-5 3l4 2l-2 3m3-8l4 3M3 15l15 5c1.5.5 3 0 3-2M4 5l8 4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.pjc7nwbke {
  stroke-opacity: 0.4;
  d: path("M14 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
