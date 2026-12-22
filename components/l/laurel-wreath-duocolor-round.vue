<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="si2gokbar"/><path class="dreaedb3y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:laurel-wreath-duocolor-round" /></template>
<style>
.dreaedb3y {
  d: path("M7 3C4 5 4 7 6 9c3-1 3-4 1-6M3 9c0 4 1 5 5 5c0-4-1-5-5-5m0 7c2 3 6 3 8 1c-2-3-6-3-8-1M17 3c3 2 3 4 1 6c-3-1-3-4-1-6m4 6c0 4-1 5-5 5c0-4 1-5 5-5m0 7c-2 3-6 3-8 1c2-3 6-3 8-1");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.si2gokbar {
  stroke-opacity: 0.4;
  d: path("m8 14l7 7m1-7l-7 7");
}

</style>
