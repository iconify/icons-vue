<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ofwvaga7g"/><path class="eydwi4rtx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-plus-corner-duotone" /></template>
<style>
.eydwi4rtx {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.127 20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2h7a2 2 0 0 1 2 2v3.535M15 18h6m-3-3v6");
}

.ft5dv1b6b {
  fill: none;
}

.ofwvaga7g {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 6a2 2 0 0 1 2 2v3.535h-.988a4.013 4.013 0 0 0-5.778 2.1a1 1 0 0 1-.599.599a4 4 0 0 0-2.508 4.79V20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2Z");
}

</style>
