<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="as385_bhd"/><path class="jbp1bgbgf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:banana-duocolor-sharp" /></template>
<style>
.as385_bhd {
  stroke-opacity: 0.4;
  d: path("M18 11a7 7 0 0 1-7 7");
}

.jbp1bgbgf {
  d: path("M14 3h4v2q3 3 3 6c0 6.5-4 10-10 10c-3.5 0-6.5-1-8-3l1-3c6 .5 10-2.5 10-7Z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
