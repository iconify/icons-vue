<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="y7imcxbak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:snapfade" /></template>
<style>
.y7imcxbak {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M16.72 16.748h14.559v14.559H16.72zm-5.576-5.71h5.576V5.461H9.567a4 4 0 0 0-4 4v7.154h5.577zm25.713 0v5.577h5.576V9.462a4 4 0 0 0-4-4H31.28v5.576zm0 25.847H31.28v5.576h7.153a4 4 0 0 0 4-4v-7.153h-5.577zm-25.713 0v-5.577H5.567v7.153a4 4 0 0 0 4 4h7.153v-5.576z");
}

</style>
