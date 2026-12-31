<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="wtuf86qqr"/><path class="zow1unbvq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-shield-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.wtuf86qqr {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 11.119a4.02 4.02 0 0 0-3.514.762a1 1 0 0 1-.438.204A4.99 4.99 0 0 0 11 16.986a7.7 7.7 0 0 0 .567 3.028V21H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h6l6 6ZM17 8l-4-4v2a2.003 2.003 0 0 0 2 2Zm1 7c.533.533 1.218 1 2 1a1 1 0 0 1 1 1c-.002 1.994-1.259 3.253-3 4c-1.741-.747-2.998-2.006-3-4a1 1 0 0 1 1-1c.782 0 1.467-.467 2-1");
}

.zow1unbvq {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h4.567M19 11V9m-6-6l6 6m-6-6v4a2 2 0 0 0 2 2h4m-1 6q1 1 2 1a1 1 0 0 1 1 1c0 2-1.25 3.25-3 4c-1.75-.75-3-2-3-4a1 1 0 0 1 1-1q1 0 2-1");
}

</style>
