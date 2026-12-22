<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="regzugbef"/><path class="w10mefbfl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:arrow-big-turn-up-left-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.regzugbef {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M13 14h-2v5l-8-8l8-8v5h2c5 0 7 5 8 13c-2-3-5-7-8-7");
}

.w10mefbfl {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M21 21c-2-3-5-7-8-7h-2v5l-8-8l8-8v5h2c5 0 7 5 8 13");
}

</style>
