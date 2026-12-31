<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e7mwwb74b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:copyright-fill-round" /></template>
<style>
.e7mwwb74b {
  fill: currentColor;
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12m11.221-3.005c.402.162.766.405 1.072.712a.999.999 0 1 0 1.414-1.414a5.2 5.2 0 0 0-1.735-1.152A5.2 5.2 0 0 0 12 6.757a5.242 5.242 0 0 0-1.972 10.102a5.2 5.2 0 0 0 1.972.384a5.2 5.2 0 0 0 1.972-.384a5.2 5.2 0 0 0 1.735-1.152a.999.999 0 1 0-1.414-1.414a3.243 3.243 0 1 1-1.072-5.298");
}

</style>
