<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fkaozfb5w"/><path class="j541cdnhj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-help-corner-duotone-sharp" /></template>
<style>
.fkaozfb5w {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m13 3l6 6h-2.3l-.375.781a1.48 1.48 0 0 1-.746.722A6 6 0 0 0 12 15.936a3.8 3.8 0 0 0 .282 1.551l1.011 2.53V21H5V3Zm0 5h4l-4-4Z");
}

.ft5dv1b6b {
  fill: none;
}

.j541cdnhj {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H5v18h8.293M13 3l6 6m-6-6v6h6m-3 7a2 2 0 1 1 2 2m0 3h.01");
}

</style>
