<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="lc4o_869k"/><path class="o3ch-ib-z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:propeller-duocolor-sharp" /></template>
<style>
.lc4o_869k {
  stroke-opacity: 0.4;
  d: path("M10.268 12.2L9 11.2L10 4h3v7.468m.732.732l1.5-.598l5.735 4.466l-1.5 2.598L13 14.932m-1 .268l-.232 1.598l-6.735 2.734l-1.5-2.598L10 13.2");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.o3ch-ib-z {
  d: path("M10 13.2a2 2 0 1 0 4 0a2 2 0 0 0-4 0");
}

</style>
