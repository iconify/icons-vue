<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="uszs0zbds"/><rect class="j3s9ivbxi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:yuh" /></template>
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

.uszs0zbds {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M18.612 19.95v5.043a3.056 3.056 0 1 1-6.112 0v-5.042m6.112 5.042v7.182m8.444-12.225v5.043a3.056 3.056 0 1 1-6.112 0v-5.042m8.444 8.099v-5.043a3.056 3.056 0 1 1 6.112 0v5.043m-6.112-5.043v-7.182");
}

</style>
