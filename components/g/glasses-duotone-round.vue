<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="u2veh3b7m"/><path class="ctc94tg-u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:glasses-duotone-round" /></template>
<style>
.ctc94tg-u {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 15a4 4 0 1 0 8 0a4 4 0 0 0-8 0m10 0a4 4 0 1 0 8 0a4 4 0 0 0-8 0m-9.916-.817l1.584-7.591A2 2 0 0 1 6.626 5H8m12.916 9.183l-1.584-7.591A2 2 0 0 0 17.374 5H16m-5 10h2");
}

.ft5dv1b6b {
  fill: none;
}

.u2veh3b7m {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 15a4 4 0 1 1 8 0a4 4 0 0 1-8 0m10 0a4 4 0 1 1 8 0a4 4 0 0 1-8 0");
}

</style>
