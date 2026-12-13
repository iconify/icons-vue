<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="hf49o_18q"/><path class="bncaqhhkn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:type-fast-sharp-two-tone" /></template>
<style>
.bncaqhhkn {
  stroke-opacity: 0.4;
  d: path("M2 11L12 11M5 16L12 16");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.hf49o_18q {
  d: path("M9 7L9 3L21 3L21 7M15 3L15 21M11 21L19 21");
}

</style>
