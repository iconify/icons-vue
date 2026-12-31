<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="z_v621bhs"/><path class="tgnogzbwy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:network-user-duocolor" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.tgnogzbwy {
  d: path("M10 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0m-2 7c0-1.105 1.79-2 4-2s4 .895 4 2Zm-4 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m7 0a1 1 0 1 0 2 0a1 1 0 0 0-2 0m7 0a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

.z_v621bhs {
  stroke-opacity: 0.4;
  d: path("M5 19v-1a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v1m-7-7v7");
}

</style>
