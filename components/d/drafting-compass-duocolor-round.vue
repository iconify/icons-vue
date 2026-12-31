<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="wstrwd36o"/><path class="xpwnyw6jq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:drafting-compass-duocolor-round" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.wstrwd36o {
  stroke-opacity: 0.4;
  d: path("M4 9a8.94 8.94 0 0 0 4 4m0 0a8.94 8.94 0 0 0 8 0m0 0a8.94 8.94 0 0 0 4-4");
}

.xpwnyw6jq {
  d: path("M10 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0m1 2L4 21m9-14l7 14");
}

</style>
