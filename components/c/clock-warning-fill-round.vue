<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sy5mmcmtd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clock-warning-fill-round" /></template>
<style>
.sy5mmcmtd {
  fill: currentColor;
  d: path("M15 15v3.421c0 .408-.248.775-.626.928A9.004 9.004 0 0 1 5.579 3.815A9.002 9.002 0 0 1 20 11.136a1 1 0 0 1-1.249.954A3 3 0 0 0 18 12c-.797 0-1.562.317-2.124.882A2.98 2.98 0 0 0 15 15m0-4.003A1 1 0 0 0 14 10h-2V7a1 1 0 0 0-2 0v4a1 1 0 0 0 1 1h3a1 1 0 0 0 1-1ZM19 18a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Zm-.99 2a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Z");
}

</style>
