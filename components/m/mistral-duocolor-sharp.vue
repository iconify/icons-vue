<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="qposynbtk"/><path class="lo788-bgb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mistral-duocolor-sharp" /></template>
<style>
.lo788-bgb {
  d: path("M5.9 12h12.2M5.9 15h1m4.6 0h1m4.6 0h1m-15 3h6.6m4.6 0h6.6");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.qposynbtk {
  stroke-opacity: 0.4;
  d: path("M5.9 6h1m10.2 0h1M5.9 9h3.8m4.6 0h3.8");
}

</style>
