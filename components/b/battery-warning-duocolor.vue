<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="jyeouccqg"/><path class="fitdbjbrd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:battery-warning-duocolor" /></template>
<style>
.fitdbjbrd {
  d: path("M7 7H5a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h2m8-10h1a2 2 0 0 1 2 2v6a2 2 0 0 1-2 2h-1m6-7v4");
}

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

</style>
