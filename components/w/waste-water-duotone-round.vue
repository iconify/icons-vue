<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="t83tqh-ox"/><path class="be3mdacdn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:waste-water-duotone-round" /></template>
<style>
.be3mdacdn {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 5h12a4 4 0 0 1 4 4v4h-6v-3a1 1 0 0 0-1-1H3zm0-2v8m8 2h10M4 21c2 0 2-2 4-2s2 2 4 2s2-2 4-2s2 2 4 2");
}

.ft5dv1b6b {
  fill: none;
}

.t83tqh-ox {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 5h12a4 4 0 0 1 4 4v4h-6v-3a1 1 0 0 0-1-1H3Z");
}

</style>
