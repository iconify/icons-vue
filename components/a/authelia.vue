<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="hrzwvi05i"/><path class="jq6kx8bii"/><path class="tbb1bkbrj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:authelia" /></template>
<style>
.hrzwvi05i {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M23 22.232a2 2 0 1 1 2 0m-2 0l-1.5 6c-.258.964 1.5 1.5 2.5 1.5s2.758-.537 2.5-1.5l-1.5-6M8.798 39.203A21.5 21.5 0 0 1 24 2.5");
}

.jq6kx8bii {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M37.423 31.75A15.5 15.5 0 1 1 16.25 10.576m11.762-1.548a15.5 15.5 0 0 1 10.96 10.96");
}

.tbb1bkbrj {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M44.767 18.435A21.5 21.5 0 0 1 24 45.499M33.5 24a9.5 9.5 0 1 1-19 0a9.5 9.5 0 0 1 19 0");
}

</style>
