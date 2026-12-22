<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="m3k9o6bar"/><path class="evgj9sb4d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:walking-duocolor-sharp" /></template>
<style>
.evgj9sb4d {
  d: path("m12 10l-1 5l3 6m-3-6l-3 6m4-11l2 3l2 1m-4-4l-3 2l-1 3");
}

.m3k9o6bar {
  stroke-opacity: 0.4;
  d: path("M12 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
