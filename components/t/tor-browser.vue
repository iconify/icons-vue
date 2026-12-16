<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<circle class="cpk0fnbgt"/><path class="njn15msyv"/><path class="b_vg2tjck"/><path class="egz9d68be"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:tor-browser" /></template>
<style>
.b_vg2tjck {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 13.72c5.678.002 10.278 4.606 10.276 10.284C34.274 29.678 29.675 34.278 24 34.28");
}

.cpk0fnbgt {
  cx: 24px;
  cy: 24px;
  r: 21.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.egz9d68be {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 7.88c8.903 0 16.12 7.217 16.12 16.12S32.903 40.12 24 40.12");
}

.njn15msyv {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 19a5 5 0 0 1 0 10");
}

</style>
