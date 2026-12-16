<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="lu_4h3y1b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:vodafone-m-pesa" /></template>
<style>
.lu_4h3y1b {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.5 13V9.5c0-2.216-1.784-4-4-4h-29c-2.216 0-4 1.784-4 4v21H26a3.25 3.25 0 0 0 0-6.5h-4a3.25 3.25 0 0 1 0-6.5h20.5v21c0 2.216-1.784 4-4 4h-29c-2.216 0-4-1.784-4-4V35");
}

</style>
