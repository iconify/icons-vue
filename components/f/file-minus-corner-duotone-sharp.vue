<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="k0f3-0btq"/><path class="cs45a_b5p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-minus-corner-duotone-sharp" /></template>
<style>
.cs45a_b5p {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H5v18h7.355M19 13V9m-6-6l6 6m-6-6v6h6m-4 8h6");
}

.ft5dv1b6b {
  fill: none;
}

.k0f3-0btq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m13 3l6 6v4h-4a3.998 3.998 0 0 0-2.645 7v1H5V3Zm0 5h4l-4-4Z");
}

</style>
