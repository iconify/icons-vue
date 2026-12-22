<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="rtkuwgbdx"/><path class="ajag6ggvt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:medal-duocolor-round" /></template>
<style>
.ajag6ggvt {
  d: path("M7 16a5 5 0 1 0 10 0a5 5 0 0 0-10 0");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.rtkuwgbdx {
  stroke-opacity: 0.4;
  d: path("M9 12L6.316 3.949A.72.72 0 0 1 7 3h2.382a1 1 0 0 1 .894.553L12 7l1.724-3.447A1 1 0 0 1 14.618 3H17a.72.72 0 0 1 .684.949L15 12");
}

</style>
