<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d_rx4pb0x"/><path class="ohpem_bsj"/><path class="m28zkyqfc"/><path class="m3frinioa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:gloves-outline-thin" /></template>
<style>
.d_rx4pb0x {
  d: path("M6 18V7a3 3 0 0 1 6 0v11Z");
}

.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.m28zkyqfc {
  d: path("M6 14h6");
}

.m3frinioa {
  d: path("M15 15h5");
}

.ohpem_bsj {
  d: path("M15 18v-8a2.5 2.5 0 0 1 5 0v8Z");
}

</style>
