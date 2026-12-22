<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k4wx0md7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-lock-corner-fill-sharp" /></template>
<style>
.k4wx0md7b {
  fill: currentColor;
  d: path("M21 11H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v6a1 1 0 0 1-1 1M7 8a1 1 0 1 0 0-2a1 1 0 0 0 0 2m5 9v3a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-6a1 1 0 0 1 1-1h9.337a1 1 0 0 1 1 1a1.03 1.03 0 0 1-.339.759A3 3 0 0 0 12 17m10 0v4a1 1 0 0 1-1 1h-6a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1a3 3 0 1 1 6 0a1 1 0 0 1 1 1m-3-1a1 1 0 0 0-2 0ZM8 17a1 1 0 1 0-2 0a1 1 0 0 0 2 0m8 1v2h4v-2Z");
}

</style>
