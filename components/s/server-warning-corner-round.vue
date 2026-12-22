<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x2_atpedd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-warning-corner-round" /></template>
<style>
.x2_atpedd {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h6a3 3 0 1 1 0 6H6a3 3 0 1 1 0-6zm2 16H6a3 3 0 1 1 0-6h8M7 7zm0 10zm11-2v3m0 3h.01");
}

</style>
