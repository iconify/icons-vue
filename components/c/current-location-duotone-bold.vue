<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="rjl4mfd8r"/><path class="lb000lblg"/><path class="bt-2ltbvu"/><path class="kjd-m8bgv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:current-location-duotone-bold" /></template>
<style>
.bt-2ltbvu {
  d: path("M5.42 14.11a7 7 0 0 1 13.16 0");
}

.kjd-m8bgv {
  d: path("M2.6 13.08a10 10 0 0 1 18.8 0");
}

.lb000lblg {
  d: path("M9 16.5a3 3 0 1 0 6 0 3 3 0 1 0 -6 0");
}

.rjl4mfd8r {
  fill: currentColor;
  d: path("M9 16.5a3 3 0 1 0 6 0 3 3 0 1 0 -6 0");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

.s0phu2bbs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

</style>
