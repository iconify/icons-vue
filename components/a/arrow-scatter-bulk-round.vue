<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w93342bcx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:arrow-scatter-bulk-round" /></template>
<style>
.w93342bcx {
  fill: currentColor;
  d: path("M5.414 5H10a1 1 0 0 1 0 2H5.414l1.293 1.293a.999.999 0 1 1-1.414 1.414l-3-3a1 1 0 0 1 0-1.414l3-3a.999.999 0 1 1 1.414 1.414ZM20 11h-4a1 1 0 0 1 0-2h1.586l-4.293-4.293a.999.999 0 1 1 1.414-1.414L19 7.586V6a1 1 0 0 1 2 0v4a.997.997 0 0 1-1 1M7 16.414V21a1 1 0 0 1-2 0v-4.586l-1.293 1.293a.999.999 0 1 1-1.414-1.414l2.999-3h.001a1 1 0 0 1 1.414 0l3 3a.999.999 0 1 1-1.414 1.414ZM14 20v-4a1 1 0 0 1 2 0v1.586l4.293-4.293a.999.999 0 1 1 1.414 1.414L17.414 19H19a1 1 0 0 1 0 2h-4a.997.997 0 0 1-1-1");
}

</style>
