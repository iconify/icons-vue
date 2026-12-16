<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<rect class="x7gvkzblr"/><path class="jucu8l5bu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:calibre-web-companion" /></template>
<style>
.jucu8l5bu {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M36.126 42.5H9.272A3.77 3.77 0 0 1 5.5 38.728V11.874m13.012.792h17.35m-17.35 8.147h17.35m-17.35 8.147h9.656");
}

.x7gvkzblr {
  width: 30.626px;
  height: 30.626px;
  x: 11.874px;
  y: 5.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 3.772px;
  ry: 3.772px;
}

</style>
