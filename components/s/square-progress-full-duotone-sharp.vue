<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="tqq3xt6cq"/><path class="rxyp98xbg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-progress-full-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.rxyp98xbg {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3h18v18H3Zm4 9a5 5 0 1 0 10 0a5 5 0 0 0-10 0");
}

.tqq3xt6cq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 17a5 5 0 1 1 .001-10.001A5 5 0 0 1 12 17");
}

</style>
