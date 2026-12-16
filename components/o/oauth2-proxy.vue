<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="ppsymcsee"/><path class="y34-s2bev"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:oauth2-proxy" /></template>
<style>
.ppsymcsee {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 2.5c11.874 0 21.5 9.626 21.5 21.5S35.874 45.5 24 45.5S2.5 35.874 2.5 24S12.126 2.5 24 2.5");
}

.y34-s2bev {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M7.5 17.5v4h33v-4l-7-5h-6l7 5zm33 12v-4h-33v4l7 5h6l-7-5zM26.75 14l.75-1.5m-.75 1.5l4.9 3.5M21.25 33l-.75 1.5m.75-1.5l-4.9-3.5");
}

</style>
