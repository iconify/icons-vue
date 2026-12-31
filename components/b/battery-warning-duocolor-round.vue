<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="jyeouccqg"/><path class="r1hc1sbyc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:battery-warning-duocolor-round" /></template>
<style>
.jyeouccqg {
  stroke-opacity: 0.4;
  d: path("M11 7v6m0 4h.01");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.r1hc1sbyc {
  d: path("M7 7H6a3 3 0 0 0-3 3v4a3 3 0 0 0 3 3h1m8-10a3 3 0 0 1 3 3v4a3 3 0 0 1-3 3m6-7v4");
}

</style>
