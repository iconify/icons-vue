<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="jnqc-hk8h"/><path class="gfd787bwi"/><path class="z9fxo3b7c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-point-plus-sharp-duotone" /></template>
<style>
.gfd787bwi {
  fill: currentColor;
  d: path("M8 6L14 6C14.5523 6 15 6.4477 15 7L15 13C15 13.5523 14.5523 14 14 14L8 14C7.4477 14 7 13.5523 7 13L7 7C7 6.4477 7.4477 6 8 6Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.jnqc-hk8h {
  stroke-opacity: 0.4;
  d: path("M2 19L2 18C2 14 4.5 10 8 10M14 10C18 10 22 8 22 4L22 3");
}

.z9fxo3b7c {
  d: path("M19 13L19 21M15 17L23 17");
}

</style>
