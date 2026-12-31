<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="b5q68cb4q"/><path class="oahznvb8t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sock-duotone" /></template>
<style>
.b5q68cb4q {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M13 5v3.172a2 2 0 0 0 .586 1.414L17 13c3.994 4.006-1.994 9.994-6 6l-5.414-5.414A2 2 0 0 1 5 12.172V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2");
}

.ft5dv1b6b {
  fill: none;
}

.oahznvb8t {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 7v1.172a2 2 0 0 0 .586 1.414L17 13c4 4-2 10-6 6l-5.414-5.414A2 2 0 0 1 5 12.172V7m0 0V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2Z");
}

</style>
