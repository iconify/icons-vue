<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="vn-l_obhj"/><path class="fmdfjbcbb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-sql-duocolor-sharp" /></template>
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

.vn-l_obhj {
  stroke-opacity: 0.4;
  d: path("M7 15H5c-2.667 0-2.667 3 0 3s2.667 3 0 3H3m7-4c0-1.1.9-2 2-2s2 .9 2 2v1c0 1.1-.9 2-2 2s-2-.9-2-2Zm2 2l2 2m3-6v6h4");
}

</style>
