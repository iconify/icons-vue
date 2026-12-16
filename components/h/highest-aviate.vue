<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="x1-hkdbce"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:highest-aviate" /></template>
<style>
.x1-hkdbce {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M5.5 38.397c10.238-8.205 4.517-22.508 26.348-26.95C19.427 20.405 29.514 34.71 5.5 38.397m19.046-10.2c6.963-4.78 4.328-16.787 17.954-18.594c-7.83 8.205-5.57 17.013-17.954 18.594");
}

</style>
