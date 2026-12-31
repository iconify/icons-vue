<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="vfwt22b1v"/><path class="r2rdnfs-g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hand-truck-duocolor-round" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.r2rdnfs-g {
  d: path("M3 3h.614a2 2 0 0 1 1.873 1.298l4.81 12.83m2.576 1.17l7.49-2.81M9 19a2 2 0 1 0 4 0a2 2 0 0 0-4 0");
}

.vfwt22b1v {
  stroke-opacity: 0.4;
  d: path("m17.086 12.446l1.873-.703a2 2 0 0 0 1.17-2.574l-1.404-3.746a2 2 0 0 0-2.575-1.17l-3.746 1.404a2 2 0 0 0-1.17 2.575l1.405 3.746a2 2 0 0 0 2.574 1.17z");
}

</style>
