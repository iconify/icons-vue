<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="mcndkccxf"/><path class="gai3lp0wo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:jotter" /></template>
<style>
.gai3lp0wo {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 40.79v-1.748c0-2.591 2.1-4.692 4.692-4.692h10.063a3.745 3.745 0 0 0 3.745-3.745v-19.65a3.745 3.745 0 0 0-3.745-3.745h-8.033A6.72 6.72 0 0 0 24 13.932v25.11");
}

.mcndkccxf {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 40.79v-1.748c0-2.591-2.1-4.692-4.692-4.692H9.245A3.745 3.745 0 0 1 5.5 30.605v-19.65A3.745 3.745 0 0 1 9.245 7.21h8.033A6.72 6.72 0 0 1 24 13.932v25.11");
}

</style>
