<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="s0bm633ck"/><path class="ehie_xb1d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:angle-sharp-duotone" /></template>
<style>
.ehie_xb1d {
  d: path("M22 21L3 21L11.6523 2.4222");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.s0bm633ck {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 21L7.1053 12.1852C10.3544 13.9258 12.3832 17.314 12.3832 21Z");
  stroke: none;
}

</style>
