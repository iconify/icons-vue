<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="w6t58ab0q"/><path class="gdp-67brd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-edit-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.gdp-67brd {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v5.535M3 16l4-4a1.415 1.415 0 0 1 2 0l2.672 2.672M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m2 13v-3l3.293-3.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L17 21z");
}

.w6t58ab0q {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 3a2 2 0 0 1 2 2v5.535h-.988a4.01 4.01 0 0 0-4.844.633l-4 4A4 4 0 0 0 10 18v3H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2Zm-5 15l3.293-3.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L17 21h-3Z");
}

</style>
