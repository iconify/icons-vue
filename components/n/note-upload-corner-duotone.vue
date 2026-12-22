<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="c80d1_wdz"/><path class="cznisrmxi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-upload-corner-duotone" /></template>
<style>
.c80d1_wdz {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M17.988 11c-1.058 0-2.072.42-2.82 1.168l-3 3a4 4 0 0 0-1.041 3.857V20H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v5.127h-.974A4 4 0 0 0 18.018 11Z");
}

.cznisrmxi {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.127 20H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v5.127M21 18l-3-3l-3 3m3-3v6");
}

.ft5dv1b6b {
  fill: none;
}

</style>
