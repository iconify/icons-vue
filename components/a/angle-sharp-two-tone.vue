<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="c_kw9z9-z"/><path class="d0tagkajd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:angle-sharp-two-tone" /></template>
<style>
.c_kw9z9-z {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 21L6.4082 12.9502C9.4572 14.4747 11.3832 17.5911 11.3832 21Z");
  stroke: none;
}

.d0tagkajd {
  d: path("M22 21L3 21L11.6523 2.4222M6.4082 12.9502C9.4572 14.4747 11.3832 17.5911 11.3832 21");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
