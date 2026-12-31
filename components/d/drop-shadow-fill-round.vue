<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xws7hsj8j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:drop-shadow-fill-round" /></template>
<style>
.xws7hsj8j {
  fill: currentColor;
  d: path("M2 7a5 5 0 0 1 5-5h6a5 5 0 0 1 5 5v6a5 5 0 0 1-5 5H7a5 5 0 0 1-5-5Zm20 1v9a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22H8a2 2 0 0 1-2-2a.997.997 0 0 1 1-1h6a6 6 0 0 0 6-6V7a1 1 0 0 1 1-1a2 2 0 0 1 2 2");
}

</style>
