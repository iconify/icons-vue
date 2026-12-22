<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="lqx9uib8u"/><path class="aes-xfbcg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-sparkline-duocolor" /></template>
<style>
.aes-xfbcg {
  d: path("m3 18l2.773-2.773a2 2 0 0 1 2.615-.186L9.4 15.8a1.744 1.744 0 0 0 2.571-.548L16 8");
}

.lqx9uib8u {
  stroke-opacity: 0.4;
  d: path("M16 4a2.828 2.828 0 1 1 4 4a2.828 2.828 0 0 1-4-4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
