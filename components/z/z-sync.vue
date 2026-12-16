<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<ellipse class="p1byr6m9w"/><path class="xwbrtbbrt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:z-sync" /></template>
<style>
.p1byr6m9w {
  cx: 26.065px;
  cy: 24px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 13.42px;
  ry: 19.5px;
}

.xwbrtbbrt {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M19.288 4.88C13.144 6.665 8.515 14.546 8.515 24c0 9.423 4.6 17.286 10.716 19.104m2.704.396c7.412 0 13.42-8.73 13.42-19.5S29.348 4.5 21.936 4.5");
}

</style>
