<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ed9njcbxl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-warning-corner-fill-sharp" /></template>
<style>
.ed9njcbxl {
  fill: currentColor;
  d: path("M3 3h18a1 1 0 0 1 1 1v6a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1m4 5a1 1 0 1 0 0-2a1 1 0 0 0 0 2m8 7v5a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-6a1 1 0 0 1 1-1h11.121a1 1 0 0 1 .969 1.249A3 3 0 0 0 15 15m4 0v3a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0M8 17a1 1 0 1 0-2 0a1 1 0 0 0 2 0m10 3h.01a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2");
}

</style>
