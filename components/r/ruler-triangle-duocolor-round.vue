<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="k_2oazb8l"/><path class="zgvuqmjvd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ruler-triangle-duocolor-round" /></template>
<style>
.k_2oazb8l {
  stroke-opacity: 0.4;
  d: path("M3 9h2m-2 4h4m-4 4h2");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.zgvuqmjvd {
  d: path("m12 11l8.586 8.586A.828.828 0 0 1 20 21H7a4 4 0 0 1-4-4V4a.828.828 0 0 1 1.414-.586z");
}

</style>
