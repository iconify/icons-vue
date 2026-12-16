<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<rect class="j3s9ivbxi"/><path class="ezmp33bcu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:get-mobile" /></template>
<style>
.ezmp33bcu {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M29.666 19.262h6.278m-3.139 9.476v-9.476M21.639 24h3.089m1.649 4.738h-4.738v-9.476h4.738M18.334 22.4a3.139 3.139 0 1 0-6.278 0v3.2a3.14 3.14 0 1 0 6.278 0h-3.139");
}

.j3s9ivbxi {
  width: 37px;
  height: 37px;
  x: 5.5px;
  y: 5.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 4px;
  ry: 4px;
}

</style>
