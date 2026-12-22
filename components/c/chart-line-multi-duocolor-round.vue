<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="uzx3-5b6i"/><path class="gmba2qb3c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-line-multi-duocolor-round" /></template>
<style>
.gmba2qb3c {
  d: path("m7 10l2.232-2.232A2.88 2.88 0 0 1 13 7.5a2.88 2.88 0 0 0 3.768-.268L21 3M3 4v12a4 4 0 0 0 4 4h14");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.uzx3-5b6i {
  stroke-opacity: 0.4;
  d: path("m7 16l2.211-1.658A3.62 3.62 0 0 1 13 14a3.42 3.42 0 0 0 3.718-.431L21 10");
}

</style>
