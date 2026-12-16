<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<circle class="cpk0fnbgt"/><path class="yq5zc0btb"/><circle class="edi79mb8h"/><path class="kqyfw1b7s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:radarr-alt" /></template>
<style>
.cpk0fnbgt {
  cx: 24px;
  cy: 24px;
  r: 21.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.edi79mb8h {
  cx: 24px;
  cy: 24px;
  r: 4.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.kqyfw1b7s {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M19.75 16.639a8.5 8.5 0 0 1 8.5 0m0 14.722a8.5 8.5 0 0 1-8.5 0M36.272 8.846l-8.022 7.793M11.728 8.846l8.022 7.793m16.522 22.515l-8.022-7.793M12.418 12.418l8.4 8.4m6.364 6.364l8.4 8.4m-23.854 3.572l8.022-7.793");
}

.yq5zc0btb {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M11.728 39.154a19.5 19.5 0 0 1 0-30.308m24.544 0a19.5 19.5 0 0 1 0 30.308");
}

</style>
