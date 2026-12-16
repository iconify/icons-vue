<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="xfnxoibdp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:dasharr" /></template>
<style>
.xfnxoibdp {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M43.5 24c0 10.77-8.73 19.5-19.5 19.5S4.5 34.77 4.5 24S13.23 4.5 24 4.5S43.5 13.23 43.5 24");
}

</style>
