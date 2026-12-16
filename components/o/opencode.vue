<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<rect transform="rotate(90 24 24)" class="qz3eg4w0f"/><path class="m02s3qbmo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:opencode" /></template>
<style>
.m02s3qbmo {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M16.112 12.314h15.776v23.371H16.112zm0 7.742h15.775");
}

.qz3eg4w0f {
  width: 39px;
  height: 31.405px;
  x: 4.5px;
  y: 8.297px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 4px;
  ry: 4px;
}

</style>
