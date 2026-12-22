<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p-g8vqwgg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-edit-corner-fill-sharp" /></template>
<style>
.p-g8vqwgg {
  fill: currentColor;
  d: path("M3 11a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v6a1 1 0 0 1-1 1Zm5-4a1 1 0 1 0-2 0a1 1 0 0 0 2 0m3 11v2a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-6a1 1 0 0 1 1-1h9.336a1.002 1.002 0 0 1 .707 1.707l-1.168 1.168A3 3 0 0 0 11 18m2 3v-3c0-.265.105-.52.293-.707l4-4a1 1 0 0 1 1.414 0l3 3a1 1 0 0 1 0 1.414l-4 4A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1m-6-3a1 1 0 1 0 0-2a1 1 0 0 0 0 2");
}

</style>
