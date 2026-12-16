<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="p95omib7r"/><path class="eg2icpbem"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:stash" /></template>
<style>
.eg2icpbem {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 24.5v12L7.5 31.163v-7.996M24 36.5l16.5-5.337v-7.996m-14.5.666l-2 .667l-2-.667M24 14l12 4l-12 4l-12-4z");
}

.p95omib7r {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m5.5 22.5l3.5-6l15-5m18.5 11l-3.5-6l-15-5m-2 12.333L20.5 27.5l-15-5M26 23.833l1.5 3.667l15-5");
}

</style>
