<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gzcrngluk"/><path class="jkteyet5y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bucket-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.gzcrngluk {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m19 10l-1.701 9.358A2 2 0 0 1 15.331 21H8.669a2 2 0 0 1-1.968-1.642L5 10Z");
}

.jkteyet5y {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 10h14l-1.701 9.358A2 2 0 0 1 15.33 21H8.669a2 2 0 0 1-1.968-1.642zm-2 0h18M5 10a7 7 0 0 1 14 0");
}

</style>
