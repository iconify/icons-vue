<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="l8-mjqjlv"/><path class="i604ut-jb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:waste-water-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.i604ut-jb {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 5h16v8h-6V9H3zm0-2v8m8 2h10M4 21c2 0 2-2 4-2s2 2 4 2s2-2 4-2s2 2 4 2");
}

.l8-mjqjlv {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 5h16v8h-6V9H3Z");
}

</style>
