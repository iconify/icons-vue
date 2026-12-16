<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="wllphgbsq"/><rect class="j3s9ivbxi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:super-mario-bros-remastered" /></template>
<style>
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

.wllphgbsq {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M36.215 36.232h2.111v2.111h-2.111zm-26.54 0h2.111v2.111H9.675zm26.54-26.575h2.111v2.111h-2.111zm-26.54 0h2.111v2.111H9.675zm12.206 21.901h4.221v4.221h-4.221zm6.332-17.866v-2.111H16.759v2.111h-2.11v8.443h4.221v-8.443h7.232v8.443h-2.094v2.111h-2.127v4.221h4.221v-4.221h4.222V13.692z");
}

</style>
