<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fxknhyepd"/><path class="goqmubcld"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-warning-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.fxknhyepd {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18 11h-1l-.665.356A3.99 3.99 0 0 0 14 15v4H7A5 5 0 0 1 7 9c2-7 11-6 11 2");
}

.goqmubcld {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 19H7A5 5 0 0 1 7 9c2-7 11-6 11 2m0 4v3m0 3h.01");
}

</style>
