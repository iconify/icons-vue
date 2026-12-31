<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="s0ona50wp"/><path class="ryh93ybet"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:floor-lamp-duocolor-round" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.ryh93ybet {
  d: path("M12 10H8a1.32 1.32 0 0 1-1.212-1.838l1.692-3.95A2 2 0 0 1 10.32 3h3.362a2 2 0 0 1 1.839 1.212l1.692 3.95A1.32 1.32 0 0 1 16 10z");
}

.s0ona50wp {
  stroke-opacity: 0.4;
  d: path("M12 10v11m-4 0h8");
}

</style>
