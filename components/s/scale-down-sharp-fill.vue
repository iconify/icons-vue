<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="efmtzpogw"/><path class="nx4ekse7l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:scale-down-sharp-fill" /></template>
<style>
.efmtzpogw {
  fill: currentColor;
  d: path("M2 11C2 10.4477 2.4477 10 3 10L13 10C13.5523 10 14 10.4477 14 11L14 21C14 21.5523 13.5523 22 13 22L3 22C2.4477 22 2 21.5523 2 21L2 11Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.nx4ekse7l {
  d: path("M21.2929 2.7071L16.1464 7.8536M16 3L16 8L21 8M3 7L3 3L7 3M9 3L13 3M21 11L21 15M21 17L21 21L17 21");
}

</style>
