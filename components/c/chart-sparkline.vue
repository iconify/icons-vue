<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ik_zsxp_j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-sparkline" /></template>
<style>
.ik_zsxp_j {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m3 18l2.773-2.773a2 2 0 0 1 2.615-.186L9.4 15.8a1.744 1.744 0 0 0 2.571-.548L16 8m0-4a2.828 2.828 0 1 1 4 4a2.828 2.828 0 0 1-4-4");
}

</style>
