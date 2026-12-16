<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="agfl7cbbv"/><path class="r1uv8obso"/><circle class="cpk0fnbgt"/><path class="to6_k8b4z"/><circle class="ein_fwbqn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:filebrowser" /></template>
<style>
.agfl7cbbv {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M14.5 34V13.1h16.325L33.5 15v19z");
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

.ein_fwbqn {
  cx: 17.25px;
  cy: 15.75px;
  r: 0.75px;
  fill: currentColor;
}

.r1uv8obso {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M28.5 14.1v6.4h-9v-6.4m7 1.9v2.5m-9 15.5v-9h13v9");
}

.to6_k8b4z {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M19.5 27h9m-9 2.5h9m-9 2.5h9");
}

</style>
