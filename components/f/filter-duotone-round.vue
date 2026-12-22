<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ij9k_nfso"/><path class="e90o83b0d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:filter-duotone-round" /></template>
<style>
.e90o83b0d {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h7a1 1 0 0 1 1 1v.172a2 2 0 0 1-.586 1.414l-4.828 4.828A2 2 0 0 0 14 12.828v3.936a2 2 0 0 1-1.106 1.789l-1.105.553A1.236 1.236 0 0 1 10 18v-5.172a2 2 0 0 0-.586-1.414L4.586 6.586A2 2 0 0 1 4 5.172V5a1 1 0 0 1 1-1z");
}

.ft5dv1b6b {
  fill: none;
}

.ij9k_nfso {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 4a1 1 0 0 1 1 1v.172a2 2 0 0 1-.586 1.414l-4.828 4.828A2 2 0 0 0 14 12.828v3.936a2 2 0 0 1-1.106 1.789l-1.105.553A1.236 1.236 0 0 1 10 18v-5.172a2 2 0 0 0-.586-1.414L4.586 6.586A2 2 0 0 1 4 5.172V5a1 1 0 0 1 1-1Z");
}

</style>
