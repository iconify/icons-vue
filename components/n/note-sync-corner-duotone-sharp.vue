<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="tvdp-vbtj"/><path class="h75a5wgei"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-sync-corner-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.h75a5wgei {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 20H4V4h16v6m1 10a3.605 3.605 0 0 1-6 0m2 0h-2v2m0-6a3.605 3.605 0 0 1 6 0m-2 0h2v-2");
}

.tvdp-vbtj {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m20 10.088l-2.792.342a7.7 7.7 0 0 0-3.457 1.256l-.104.071l-.01.007a7.5 7.5 0 0 0-1.906 1.92l-.012.018l-.033.049A4 4 0 0 0 11 16v4H4V4h16Z");
}

</style>
