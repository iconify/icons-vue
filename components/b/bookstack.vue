<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="tm_pq8b-r"/><path class="zut9k9_lt"/><path class="asj0s8jvc"/><path class="a8zvddefr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:bookstack" /></template>
<style>
.a8zvddefr {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M21.239 36.854L6.059 28.09s-1.236-2.79 0-4.674l15.18 8.764l21.25-12.269v4.674zm9.613-28.336l-9.107 5.258l3.541.292l.506 2.045l9.108-5.258z");
}

.asj0s8jvc {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m21.239 27.505l21.25-12.269v4.674L21.24 32.179L6.06 23.415s-1-2.907 0-4.674z");
}

.tm_pq8b-r {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m21.239 41.527l-15.18-8.764s-1.236-2.79 0-4.674l15.18 8.764l21.25-12.269v4.674z");
}

.zut9k9_lt {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m21.239 27.505l21.25-12.269l-15.178-8.763L6.06 18.742z");
}

</style>
