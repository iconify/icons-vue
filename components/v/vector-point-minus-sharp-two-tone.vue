<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="iuyywqbib"/><path class="pt82cpb-g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-point-minus-sharp-two-tone" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.iuyywqbib {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M8 7L14 7C14.5523 7 15 7.4477 15 8L15 14C15 14.5523 14.5523 15 14 15L8 15C7.4477 15 7 14.5523 7 14L7 8C7 7.4477 7.4477 7 8 7Z");
  stroke: none;
}

.pt82cpb-g {
  d: path("M8 8L14 8L14 14L8 14L8 8ZM2 20L2 19C2 15 4.5 11 8 11M14 11C18 11 22 9 22 5L22 4M15 19L23 19");
}

</style>
