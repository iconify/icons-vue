<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="djaiomjfb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:netdata" /></template>
<style>
.djaiomjfb {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.5 24c0 8.56-6.94 15.5-15.5 15.5h-6.5l-15-31H27c8.56 0 15.5 6.94 15.5 15.5");
}

</style>
