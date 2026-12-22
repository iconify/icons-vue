<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="cx3-qccxx"/><path class="kl25c0fzx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-tree-duocolor-round" /></template>
<style>
.cx3-qccxx {
  stroke-opacity: 0.4;
  d: path("M17 11v3a2 2 0 1 0 4 0v-3a2 2 0 1 0-4 0m2 5v4");
}

.kl25c0fzx {
  d: path("M3 20h18M3 20V8a4 4 0 0 1 4-4h2a4 4 0 0 1 4 4v12M7 8h2m-2 4h2m-1 4v4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
