<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="xyfh_h_oy"/><path class="fmdfjbcbb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-sh-duocolor-sharp" /></template>
<style>
.fmdfjbcbb {
  d: path("M5 11V3h8m6 6v2m-6-8l6 6m-6-6v6h6");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.xyfh_h_oy {
  stroke-opacity: 0.4;
  d: path("M10 15H8c-2.667 0-2.667 3 0 3s2.667 3 0 3H6m8-6v6m4-6v6m-4-3h4");
}

</style>
