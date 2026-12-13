<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="zn02t1n3o"/><path class="e5nggseze"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:file-sh-sharp" /></template>
<style>
.e5nggseze {
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
  d: path("M10.3143 16.6827L10.2525 16.533C9.9155 15.717 9.0145 15.25 8.0025 15.25C6.7655 15.25 5.7525 16.067 5.7525 17.117C5.7525 19.567 10.2525 17.933 10.2525 20.383C10.2525 21.433 9.2405 22.25 8.0025 22.25C6.9895 22.25 6.0905 21.783 5.7525 20.967L5.6904 20.8171M13.7525 14.5L13.7525 23M18.2525 14.5L18.2525 23M13.7525 18.75L18.2525 18.75");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.zn02t1n3o {
  d: path("M4 12L4 2L14 2L20 8L20 12M14 2L14 8L20 8");
}

</style>
