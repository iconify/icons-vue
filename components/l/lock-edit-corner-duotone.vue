<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="raj1jcb0d"/><path class="ygh5kvw-t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lock-edit-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.raj1jcb0d {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m15.168 11.168l-4 4A4 4 0 0 0 10 18v3H6a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2h10.02l-.294 1.401a1 1 0 0 1-.328.554a4 4 0 0 0-.23.213M14 18l3.293-3.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L17 21h-3Z");
}

.ygh5kvw-t {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 21H6a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2h10.02M8 9V7a4 4 0 0 1 8 0v2m-2 12v-3l3.293-3.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L17 21z");
}

</style>
