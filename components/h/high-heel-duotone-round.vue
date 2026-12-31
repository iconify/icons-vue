<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="w6jyl8bml"/><path class="bz6-3x7ww"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:high-heel-duotone-round" /></template>
<style>
.bz6-3x7ww {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 4c3 5 7 8.5 12 10c3 .8 6 1 6 3a3 3 0 0 1-3 3h-4c-2.5-2.5-5-7-11-7Zm0 9v7");
}

.ft5dv1b6b {
  fill: none;
}

.w6jyl8bml {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 4c2.795 4.656 6.711 8.411 12 10c3 .8 6 1 6 3a3 3 0 0 1-3 3h-4c-2.5-2.5-5-7-11-7Z");
}

</style>
