<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oij2wvvtd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-vue-round" /></template>
<style>
.oij2wvvtd {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 11V7a4 4 0 0 1 4-4h4m6 6v2m-6-8l6 6m-6-6v4a2 2 0 0 0 2 2h4M3 15l2 6l2-6m3 0v4c0 1.1.9 2 2 2s2-.9 2-2v-4m7 0h-4v6h4m-4-3h3");
}

</style>
