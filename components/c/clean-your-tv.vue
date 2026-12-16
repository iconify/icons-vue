<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<rect class="f3k05abxc"/><path class="euzb2fbws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:clean-your-tv" /></template>
<style>
.euzb2fbws {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M17.952 36.283h12.096a1.067 1.067 0 1 1 0 2.135H17.952a1.067 1.067 0 1 1 0-2.135");
}

.f3k05abxc {
  width: 36px;
  height: 22.064px;
  x: 6px;
  y: 9.582px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 6.387px;
  ry: 6.387px;
}

</style>
