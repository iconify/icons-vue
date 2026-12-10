<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="z3-nz-hgp"/><path class="ujq-sabfc"/><path class="g597t8mkr"/><path class="h_z6hlt9w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:sunhat-duotone-bold" /></template>
<style>
.g597t8mkr {
  d: path("M7 16v-5a5 5 0 0 1 10 0v5");
}

.h_z6hlt9w {
  d: path("M2 15c3 3 17 3 20 0");
}

.s0phu2bbs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

.ujq-sabfc {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M2 15c3 3 17 3 20 0");
  opacity: var(--svg-opacity--0-2, 0.2);
}

.z3-nz-hgp {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M7 16v-5a5 5 0 0 1 10 0v5");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
