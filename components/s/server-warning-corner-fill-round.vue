<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kh2yfrb0r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-warning-corner-fill-round" /></template>
<style>
.kh2yfrb0r {
  fill: currentColor;
  d: path("M6 3h12a4 4 0 0 1 0 8H6a4 4 0 0 1 0-8m1 5a1 1 0 1 0 0-2a1 1 0 0 0 0 2m8 7v5a1 1 0 0 1-1 1H6a4 4 0 0 1 0-8h8.121a1 1 0 0 1 .969 1.249A3 3 0 0 0 15 15m4 0v3a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0M8 17a1 1 0 1 0-2 0a1 1 0 0 0 2 0m10 3h.01a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2");
}

</style>
