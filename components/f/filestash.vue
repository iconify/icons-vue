<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<circle class="eosesfbnr"/><path class="t_k0exbtj"/><path class="t8emq75ws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:filestash" /></template>
<style>
.eosesfbnr {
  cx: 15.75px;
  cy: 28.25px;
  r: 8.25px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.t_k0exbtj {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 28.25a8.25 8.25 0 1 1 8.25 8.25");
}

.t8emq75ws {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M15.75 19.75a8.25 8.25 0 0 1 16.5 0m0 16.75h-16.5");
}

</style>
