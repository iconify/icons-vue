<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="krbiq4bxb"/><path class="okf46p53p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:table-tennis-duocolor-round" /></template>
<style>
.krbiq4bxb {
  stroke-opacity: 0.4;
  d: path("M19 4a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.okf46p53p {
  d: path("M13 16a6.708 6.708 0 1 1 3-3l4.293 4.293a1 1 0 0 1 0 1.414l-1.586 1.586a1 1 0 0 1-1.414 0zm3-9l-9 9");
}

</style>
