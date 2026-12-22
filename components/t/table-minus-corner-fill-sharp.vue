<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ydmiciqsb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:table-minus-corner-fill-sharp" /></template>
<style>
.ydmiciqsb {
  fill: currentColor;
  d: path("M11 8H3V4a1 1 0 0 1 1-1h7Zm2 0V3h7a1 1 0 0 1 1 1v4Zm7 6H3v-4h18v3a1 1 0 0 1-1 1M3 16h8.222q.001.02.02.024a.95.95 0 0 1 .734.734q.005.019.024.02V20a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1Zm12 0h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
