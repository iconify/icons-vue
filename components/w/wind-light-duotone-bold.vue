<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="e6z8y4blq"/><path class="y80_6tbjf"/><path class="sa97qab2r"/><path class="ioxm8ocul"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:wind-light-duotone-bold" /></template>
<style>
.e6z8y4blq {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M3 9h11a3 3 0 1 0 -3 -3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

.ioxm8ocul {
  d: path("M7 19h14");
}

.s0phu2bbs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

.sa97qab2r {
  d: path("M3 9h11a3 3 0 1 0 -3 -3");
}

.y80_6tbjf {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M7 19h14");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
