<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o06w8lbva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-sql-round" /></template>
<style>
.o06w8lbva {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 11V7a4 4 0 0 1 4-4h4m6 6v2m-6-8l6 6m-6-6v4a2 2 0 0 0 2 2h4M7 15H5c-2.667 0-2.667 3 0 3s2.667 3 0 3H3m7-4c0-1.1.9-2 2-2s2 .9 2 2v1c0 1.1-.9 2-2 2s-2-.9-2-2Zm2 2l2 2m3-6v6h4");
}

</style>
