<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="o-qn0mb1u"/><path class="surptvzqn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:network-mesh-duocolor-round" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.o-qn0mb1u {
  stroke-opacity: 0.4;
  d: path("M7 5h10m2 2v10m-2 2H7m-2-2V7m1.414-.586l11.172 11.172m0-11.172L6.414 17.586");
}

.surptvzqn {
  d: path("M3 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0m14 0a2 2 0 1 0 4 0a2 2 0 0 0-4 0m0 14a2 2 0 1 0 4 0a2 2 0 0 0-4 0M3 19a2 2 0 1 0 4 0a2 2 0 0 0-4 0");
}

</style>
