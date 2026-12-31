<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="jjv4zob3w"/><path class="f3la6mb4o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-shield-corner-duocolor-round" /></template>
<style>
.f3la6mb4o {
  d: path("M11.242 20H7a4 4 0 0 1-4-4V6a2 2 0 0 1 2-2h5l2 2h5a4 4 0 0 1 4 4v1.515");
}

.jjv4zob3w {
  stroke-opacity: 0.4;
  d: path("M18 15q1 1 2 1a1 1 0 0 1 1 1c0 2-1.25 3.25-3 4c-1.75-.75-3-2-3-4a1 1 0 0 1 1-1q1 0 2-1");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
