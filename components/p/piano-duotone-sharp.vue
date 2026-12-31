<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="e02bov0bs"/><path class="e_ggtkrqn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:piano-duotone-sharp" /></template>
<style>
.e_ggtkrqn {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 9a6 6 0 0 1 6-6c5 0 4.5 7 9 7a3 3 0 0 1 3 3v8H3zm0 5h18M8 14v3m4-3v3m4-3v3");
}

.e02bov0bs {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 9a6 6 0 0 1 6-6c5 0 4.5 7 9 7a3 3 0 0 1 3 3v8H3Z");
}

.ft5dv1b6b {
  fill: none;
}

</style>
