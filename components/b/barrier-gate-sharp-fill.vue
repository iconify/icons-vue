<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path clip-rule="evenodd" class="adubq7bcr"/><path class="jb6u9jb9r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:barrier-gate-sharp-fill" /></template>
<style>
.adubq7bcr {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M8 14L8 21L2 21L2 3C2 2.4477 2.4477 2 3 2L7 2C7.5523 2 8 2.4477 8 3L8 7L22 7C22.5523 7 23 7.4477 23 8L23 13C23 13.5523 22.5523 14 22 14ZM10.032 12L12.268 12L13.768 9L11.532 9ZM15.032 12L17.268 12L18.768 9L16.532 9Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.jb6u9jb9r {
  d: path("M1 21L9 21");
}

</style>
