<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ncjwjtbqn"/><path class="qpo8r4b9t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-progress-quarter-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.ncjwjtbqn {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 7a5 5 0 0 1 5 5h-5Z");
}

.qpo8r4b9t {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3h18v18H3Zm9 9V7a5 5 0 0 1 5 5Z");
}

</style>
