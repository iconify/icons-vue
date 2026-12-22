<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="aab36wrcq"/><path class="ev4mlpbap"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-edit-corner-duotone-sharp" /></template>
<style>
.aab36wrcq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 4v6.127h-.975a4 4 0 0 0-3.857 1.041l-4 4A4 4 0 0 0 10 18v2H4V4Zm-6 14l4-4l3 3l-4 4h-3Z");
}

.ev4mlpbap {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 20H4V4h16v6.127M14 21v-3l4-4l3 3l-4 4Z");
}

.ft5dv1b6b {
  fill: none;
}

</style>
