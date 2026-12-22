<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pz9aw6slc"/><path class="e3bncmkee"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-arch-duocolor-sharp" /></template>
<style>
.e3bncmkee {
  d: path("M3 21h18M4 21V5h16v16");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.pz9aw6slc {
  stroke-opacity: 0.4;
  d: path("M8 21v-6a4 4 0 1 1 8 0v6");
}

</style>
