<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="aoiw5ibnx"/><path class="arhh37bqc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-upload-corner-duotone-sharp" /></template>
<style>
.aoiw5ibnx {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 11.127h-.974A4 4 0 0 0 18.018 11h-.03c-1.058 0-2.072.42-2.82 1.168l-3 3a4 4 0 0 0-1.041 3.857V20H4V4h16Z");
}

.arhh37bqc {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.127 20H4V4h16v7.127M21 18l-3-3l-3 3m3-3v6");
}

.ft5dv1b6b {
  fill: none;
}

</style>
