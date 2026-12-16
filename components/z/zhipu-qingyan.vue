<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="zv5qvy1km"/><path class="k8f8fy0ok"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:zhipu-qingyan" /></template>
<style>
.k8f8fy0ok {
  fill: none;
  stroke: currentColor;
  stroke-dashoffset: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M38.303 10.147a14.247 20.297 54.749 0 1-7.85 23.343a14.247 20.297 54.749 0 1-24.962.55a14.247 20.297 54.749 0 1 7.851-23.342a14.247 20.297 54.749 0 1 24.961-.551");
}

.zv5qvy1km {
  fill: none;
  stroke: currentColor;
  stroke-dashoffset: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M44.607 28.506a20.412 13.91 0 0 1-20.412 13.91a20.412 13.91 0 0 1-20.412-13.91a20.412 13.91 0 0 1 20.412-13.911a20.412 13.91 0 0 1 20.412 13.91");
}

</style>
