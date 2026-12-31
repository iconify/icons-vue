<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="f-_ibmual"/><path class="a_38jnnbq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:soap-dispenser-duotone-round" /></template>
<style>
.a_38jnnbq {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 12a3 3 0 0 1 3-3h4a3 3 0 0 1 3 3v6a3 3 0 0 1-3 3h-4a3 3 0 0 1-3-3Zm3-3V8a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v1m-2-2V3M9 3h4a2 2 0 0 1 2 2");
}

.f-_ibmual {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M10 9V8a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v1a3 3 0 0 1 3 3v6a3 3 0 0 1-3 3h-4a3 3 0 0 1-3-3v-6a3 3 0 0 1 3-3");
}

.ft5dv1b6b {
  fill: none;
}

</style>
