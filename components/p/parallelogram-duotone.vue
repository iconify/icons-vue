<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="auhmu-bzd"/><path class="oatil6b_w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:parallelogram-duotone" /></template>
<style>
.auhmu-bzd {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M17.174 20.217a1 1 0 0 1-.976.783H4a.803.803 0 0 1-.783-.976L6.826 3.783A1 1 0 0 1 7.802 3H20a.803.803 0 0 1 .783.976Z");
}

.ft5dv1b6b {
  fill: none;
}

.oatil6b_w {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m19 12l-1.826 8.217a1 1 0 0 1-.976.783H4a.802.802 0 0 1-.783-.976l3.609-16.24A1 1 0 0 1 7.802 3H20c.513 0 .894.475.783.976z");
}

</style>
