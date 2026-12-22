<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="juylqzbko"/><path class="ris1n3wxe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-return-corner-duocolor-sharp" /></template>
<style>
.juylqzbko {
  stroke-opacity: 0.4;
  d: path("M21 15v3h-7m3-3l-3 3l3 3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.ris1n3wxe {
  d: path("M10 19H3V5h18v6M3 9h18M7 15h4");
}

</style>
