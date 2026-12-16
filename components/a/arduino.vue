<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="sqoiz5_1r"/><path class="q1775bh-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:arduino" /></template>
<style>
.q1775bh-y {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M34.5 14.5c-10.5 1-10.5 18-21 19M10 24h6m16 0h6m-3-3v6");
}

.sqoiz5_1r {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M13.5 33.5c-3.573 0-6.874-1.406-8.66-4.5a10 10 0 0 1 0-10c1.786-3.094 5.088-4.5 8.66-4.5m21 19c3.573 0 6.874-1.406 8.66-4.5s1.786-6.906 0-10s-5.088-4.5-8.66-4.5m-21 0c10.5 1 10.5 18 21 19");
}

</style>
