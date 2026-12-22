<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="mb0bkgb7u"/><path class="p1twmlryx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-lock-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.mb0bkgb7u {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 9h-2.299l-.065.126l-.349.693a1.5 1.5 0 0 1-.727.693a6 6 0 0 0-1.281.772l-.042.035a6.04 6.04 0 0 0-2.091 3.334a1 1 0 0 1-.17.368A5 5 0 0 0 11 18v2c-.002.335.03.672.095 1H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h6Zm-4-1h2l-4-4v2a2.003 2.003 0 0 0 2 2");
}

.p1twmlryx {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h4m2-18l6 6m-6-6v4a2 2 0 0 0 2 2h4m-4 9a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2a1 1 0 0 1-1 1h-4a1 1 0 0 1-1-1Zm1-1v-1a2 2 0 1 1 4 0v1");
}

</style>
