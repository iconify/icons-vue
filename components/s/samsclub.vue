<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="eg5-7acss"/><path class="n-4of3b8y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:samsclub" /></template>
<style>
.eg5-7acss {
  fill: none;
  stroke: currentColor;
  stroke-dashoffset: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M2.5 24L20.045 6.455L37.589 24L20.045 41.545Z");
}

.n-4of3b8y {
  fill: none;
  stroke: currentColor;
  stroke-dashoffset: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M10.41 24L27.956 6.455L45.5 24L27.955 41.545Z");
}

</style>
