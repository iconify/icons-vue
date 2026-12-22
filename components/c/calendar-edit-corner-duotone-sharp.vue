<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="f9e989bvz"/><path class="ehhpxubbp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-edit-corner-duotone-sharp" /></template>
<style>
.ehhpxubbp {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 21H4V5h16v4M4 9h16M8 3v2m8-2v2m-2 16v-3l4-4l3 3l-4 4Z");
}

.f9e989bvz {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 5v4l-1 .015l-2.739 1.375a4 4 0 0 0-1.093.778l-4 4A4 4 0 0 0 10 18v3H4V5Zm-6 13l4-4l3 3l-4 4h-3Z");
}

.ft5dv1b6b {
  fill: none;
}

</style>
