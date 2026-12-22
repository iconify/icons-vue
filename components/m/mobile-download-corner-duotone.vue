<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hn7nm4b8s"/><path class="qcayv8bym"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-download-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.hn7nm4b8s {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m12.014 13.344l-.014.005l-.773 3.302a4 4 0 0 0 .819 4.054A1.96 1.96 0 0 1 11 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v8.344Z");
}

.qcayv8bym {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.942 20.765c-.281.15-.602.235-.942.235H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v8.344M15 18l3 3l3-3m-3 3v-6");
}

</style>
