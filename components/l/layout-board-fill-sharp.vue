<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ctz2tq-6e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:layout-board-fill-sharp" /></template>
<style>
.ctz2tq-6e {
  fill: currentColor;
  d: path("M11 8H3V4a1 1 0 0 1 1-1h7Zm10 6h-8V3h7a1 1 0 0 1 1 1Zm-10-4v11H4a1 1 0 0 1-1-1V10Zm2 11v-5h8v4a1 1 0 0 1-1 1Z");
}

</style>
