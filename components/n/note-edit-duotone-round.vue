<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="amkgh5bfk"/><path class="m94m53b5l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-edit-duotone-round" /></template>
<style>
.amkgh5bfk {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m9 12l8.293-8.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L12 15H9Z");
}

.ft5dv1b6b {
  fill: none;
}

.m94m53b5l {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 4H8a4 4 0 0 0-4 4v8a4 4 0 0 0 4 4h8a4 4 0 0 0 4-4v-3M9 15v-3l8.293-8.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L12 15zm6-9l3 3");
}

</style>
