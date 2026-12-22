<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="b5dxxw4-u"/><path class="f5fkpeb-r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-pause-corner-duotone-sharp" /></template>
<style>
.b5dxxw4-u {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m13 3l6 6v2h-3a4 4 0 0 0-4 4v6H5V3Zm0 5h4l-4-4Z");
}

.f5fkpeb-r {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H5v18h7m7-10V9m-6-6l6 6m-6-6v6h6m-3 6v6m4-6v6");
}

.ft5dv1b6b {
  fill: none;
}

</style>
