<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<rect class="j3s9ivbxi"/><circle class="euy0rqjws"/><circle class="b_mst3ogd"/><circle class="x3xelebky"/><circle class="uvp6u6b3h"/><circle class="jjob48b0l"/><circle class="gz25fd7ea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:embargo" /></template>
<style>
.b_mst3ogd {
  cx: 16.685px;
  cy: 24px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.euy0rqjws {
  cx: 16.685px;
  cy: 15.104px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.gz25fd7ea {
  cx: 31.315px;
  cy: 32.896px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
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

.jjob48b0l {
  cx: 31.315px;
  cy: 24px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.uvp6u6b3h {
  cx: 31.315px;
  cy: 15.104px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.x3xelebky {
  cx: 16.685px;
  cy: 32.896px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

</style>
