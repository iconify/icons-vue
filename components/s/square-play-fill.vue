<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w_ydqwbwo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-play-fill" /></template>
<style>
.w_ydqwbwo {
  fill: currentColor;
  d: path("M5 2h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3m4 7v6c0 .239.075.47.216.664c.257.353.685.508 1.112.508c.39 0 .771-.104 1.119-.278l4-2a2.116 2.116 0 0 0 0-3.788l-4-2a2.5 2.5 0 0 0-1.119-.278c-.427 0-.855.155-1.112.508A1.13 1.13 0 0 0 9 9");
}

</style>
