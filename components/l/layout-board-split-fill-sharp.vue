<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x8kfz_bch"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:layout-board-split-fill-sharp" /></template>
<style>
.x8kfz_bch {
  fill: currentColor;
  d: path("M11 3v8H3V4a1 1 0 0 1 1-1Zm2 5V3h7a1 1 0 0 1 1 1v4Zm0 6v-4h8v4Zm-2-1v8H4a1 1 0 0 1-1-1v-7Zm2 3h8v4a1 1 0 0 1-1 1h-7Z");
}

</style>
