<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ynp3c5bbt"/><path class="wrebv2usd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:github-copilot-duocolor-sharp" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.wrebv2usd {
  d: path("M5 10V8c0-1.7 1-2.3 2.5-2.7c1.5-.5 3-.8 4.5-.8s3 .3 4.5.8C18 5.7 19 6.3 19 8v2m-7-5.5V10m-7 0c0 1.7 1.4 2 3.5 2s3.5-.3 3.5-2m0 0c0 1.7 1.4 2 3.5 2s3.5-.3 3.5-2m-9 5v1.5m4-1.5v1.5");
}

.ynp3c5bbt {
  stroke-opacity: 0.4;
  d: path("M5 10c0 1.3-2 1.7-2 3v2.5c.5 2.8 3.5 4 7 4h4c3.5 0 6.5-1.2 7-4V13c0-1.3-2-1.7-2-3");
}

</style>
