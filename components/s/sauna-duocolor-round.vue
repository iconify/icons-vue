<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="n70m38b5e"/><path class="n1ks1ml6u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sauna-duocolor-round" /></template>
<style>
.n1ks1ml6u {
  d: path("m7 10l-2 5h8l2 6M7 10l3 2M7 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0M3 19h7");
}

.n70m38b5e {
  stroke-opacity: 0.4;
  d: path("M15 10q1.334-1.5 0-3t0-3m5 6q1.334-1.5 0-3t0-3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
