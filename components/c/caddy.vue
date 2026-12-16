<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="hddw-ab1t"/><path class="b9r-mmbyc"/><path class="u0lnwfbnc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:caddy" /></template>
<style>
.b9r-mmbyc {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M43.625 18.586A20.919 20.919 0 0 1 14.25 42.802m-6.856-5.355A20.92 20.92 0 1 1 41.16 12.915");
}

.hddw-ab1t {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M13.541 30.393v-5.811c0-1.162 1.162-2.324 2.324-2.324h16.27c1.163 0 2.325 1.162 2.325 2.324V35.04c0 1.162-1.162 2.324-2.325 2.324h-11.04M18.19 22.258v-5.23c0-3.487 2.323-5.81 5.81-5.81s5.81 2.323 5.81 5.81v5.23");
}

.u0lnwfbnc {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M17.027 38.528a4.649 4.649 0 1 1-9.297 0a4.649 4.649 0 1 1 9.297 0M45.5 15.866a2.905 2.905 0 1 1-5.81 0a2.905 2.905 0 0 1 5.81 0m-5.23 1.743l-4.097 2.926m-13.768 9.834l-6.54 4.672");
}

</style>
