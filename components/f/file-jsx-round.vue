<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ldlhudben"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-jsx-round" /></template>
<style>
.ldlhudben {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 11V7a4 4 0 0 1 4-4h4m6 6v2m-6-8l6 6m-6-6v4a2 2 0 0 0 2 2h4M7 15v4c0 1.1-.9 2-2 2s-2-.9-2-2m11-4h-2c-2.667 0-2.667 3 0 3s2.667 3 0 3h-2m7-6l4 6m0-6l-4 6");
}

</style>
