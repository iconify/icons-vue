<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="occ6ghbks"/><path class="n7sq4abaq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:grid-2x2-minus-sharp-duotone" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.n7sq4abaq {
  d: path("M15 20L23 20");
}

.occ6ghbks {
  stroke-opacity: 0.4;
  d: path("M2 12L20 12L20 3L2 3L2 21L11 21L11 3");
}

</style>
