<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="beybahbtc"/><path class="n-ycpp9kb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bomb-duocolor-round" /></template>
<style>
.beybahbtc {
  stroke-opacity: 0.4;
  d: path("m16.5 7.5l2.207-2.207A1 1 0 0 0 19 4.586V4a1 1 0 0 1 1-1h1");
}

.n-ycpp9kb {
  d: path("M16 11a6.708 6.708 0 1 1-3-3l2-2l3 3Zm-9 3a3 3 0 0 1 3-3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
