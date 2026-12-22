<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vbf3nibcj"/><path class="esyhm9p_s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-plus-corner-duotone-sharp" /></template>
<style>
.esyhm9p_s {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.535 21H3V3h18v8.535M3 16l5-5l4.172 4.172M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m3 10h6m-3-3v6");
}

.ft5dv1b6b {
  fill: none;
}

.vbf3nibcj {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 11.535h-.988a4.013 4.013 0 0 0-5.778 2.1a1 1 0 0 1-.599.599a4.01 4.01 0 0 0-2.1 5.778V21H3V3h18Z");
}

</style>
