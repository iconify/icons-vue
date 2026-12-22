<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o-4zuxbqo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-warning-corner-fill" /></template>
<style>
.o-4zuxbqo {
  fill: currentColor;
  d: path("M5 3h14a3 3 0 0 1 3 3v2a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3m2 5a1 1 0 1 0 0-2a1 1 0 0 0 0 2m8 7v5a1 1 0 0 1-1 1H5a3 3 0 0 1-3-3v-2a3 3 0 0 1 3-3h9.121a1 1 0 0 1 .969 1.249A3 3 0 0 0 15 15m4 0v3a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0M8 17a1 1 0 1 0-2 0a1 1 0 0 0 2 0m10 3h.01a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2");
}

</style>
