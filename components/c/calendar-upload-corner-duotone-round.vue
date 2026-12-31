<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="b-5z6m08t"/><path class="s3g2ew_7t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-upload-corner-duotone-round" /></template>
<style>
.b-5z6m08t {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 9v2.127h-.974A4 4 0 0 0 18.018 11h-.03c-1.058 0-2.072.42-2.82 1.168l-3 3a4.01 4.01 0 0 0-.633 4.844V21H8a4 4 0 0 1-4-4V9a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4");
}

.ft5dv1b6b {
  fill: none;
}

.s3g2ew_7t {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.535 21H8a4 4 0 0 1-4-4V9a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4v2.127M4 9h16M8 3v2m8-2v2m5 13l-3-3l-3 3m3-3v6");
}

</style>
