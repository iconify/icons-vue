<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="qnajt0b5h"/><circle class="cpk0fnbgt"/><ellipse class="ii-omexch"/><ellipse class="h9q_zwbij"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:shijima" /></template>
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

.h9q_zwbij {
  cx: 35.057px;
  cy: 32.078px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 1.22px;
  ry: 4.079px;
}

.ii-omexch {
  cx: 10.894px;
  cy: 32.078px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 1.22px;
  ry: 4.079px;
}

.qnajt0b5h {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M2.72 27.05C7.64 20.7 15.34 16.62 24 16.62s16.36 4.08 21.28 10.43");
}

</style>
