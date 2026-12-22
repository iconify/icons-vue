<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k2l41d4ve"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:layout-board-split-fill" /></template>
<style>
.k2l41d4ve {
  fill: currentColor;
  d: path("M11 3v8H3V6a3 3 0 0 1 3-3Zm2 5V3h5a3 3 0 0 1 3 3v2Zm0 6v-4h8v4Zm-2-1v8H6a3 3 0 0 1-3-3v-5Zm2 3h8v2a3 3 0 0 1-3 3h-5Z");
}

</style>
