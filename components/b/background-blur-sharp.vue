<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sd64xtlaf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:background-blur-sharp" /></template>
<style>
.sd64xtlaf {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3h18v18H3Zm3 7h.01M6 14h.01M10 6h.01m-.51 4a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01m-.51 4a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01M10 18h.01M14 6h.01m-.51 4a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01m-.51 4a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01M14 18h.01M18 10h.01M18 14h.01");
}

</style>
