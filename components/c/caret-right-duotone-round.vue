<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="u9h1ntb_i"/><path class="b6r6r-b2n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:caret-right-duotone-round" /></template>
<style>
.b6r6r-b2n {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 12V9c0-.369.446-.554.707-.293l2.586 2.586a1 1 0 0 1 0 1.414l-2.586 2.586A.414.414 0 0 1 10 15z");
}

.ft5dv1b6b {
  fill: none;
}

.u9h1ntb_i {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M10 12V9a.414.414 0 0 1 .707-.293l2.586 2.586a1 1 0 0 1 0 1.414l-2.586 2.586A.415.415 0 0 1 10 15Z");
}

</style>
