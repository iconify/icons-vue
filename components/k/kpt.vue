<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<rect class="j3s9ivbxi"/><path class="nwxhvqbxq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:kpt" /></template>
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

.nwxhvqbxq {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M11.838 16.178v11.696m.001-2.484l5.294-5.268m-3.609 3.591l4.162 4.144M28.84 17.713v8.7a1.46 1.46 0 0 0 1.461 1.461h1.397m-2.859-7.748h2.859M20.32 24.95a2.924 2.924 0 1 0 5.848 0v-1.9a2.924 2.924 0 1 0-5.848 0m0-2.924v11.696m13.754-11.696h2.088v2.088h-2.088zm0 5.66h2.088v2.088h-2.088z");
}

</style>
