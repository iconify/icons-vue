<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="jbe0zxb3k"/><path class="vjmbm67ot"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-share-corner-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.jbe0zxb3k {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 11h-3a4 4 0 0 0-3.966 3.438a3.9 3.9 0 0 0 .183 1.883c.125.362.033.764-.237 1.035l-.812.812A4 4 0 0 0 11.121 20H4V4h16Z");
}

.vjmbm67ot {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 20H4V4h16v7m-3 4h4v4m0-4l-6 6");
}

</style>
