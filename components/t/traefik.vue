<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="vdfhedb-r"/><path class="kvxf9-bbk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:traefik" /></template>
<style>
.kvxf9-bbk {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 24c-10.5-4.5-18.5 1.5-18.5 5.5s5 7 9 7S22 32 23 28zm0 0c10.5 4.5 18.5-1.5 18.5-5.5s-5-7-9-7S26 16 25 20z");
}

.vdfhedb-r {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m24 24l1-4c1-4-3-8.5-7-8.5s-7.5.5-9 3.5m15 9l-1 4c-1 4 3 8.5 7 8.5s7.5-.5 9-3.5");
}

</style>
