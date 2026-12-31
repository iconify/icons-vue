<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="r8xp01b0d"/><path class="q1hox261i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hat-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.q1hox261i {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 12.64L8 6l4 2l4-2l2 6.64M12 12c5 0 9 1 9 3s-4 3-9 3s-9-1-9-3s4-3 9-3");
}

.r8xp01b0d {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M6 12.64L8 6l4 2l4-2l2 6.64h-.007c1.088.293 3.005.963 3.007 2.36c0 2-4 3-9 3s-9-1-9-3c.002-1.397 1.919-2.067 3.007-2.36Z");
}

</style>
