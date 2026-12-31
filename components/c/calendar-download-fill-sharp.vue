<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bnpmz5b2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-download-fill-sharp" /></template>
<style>
.bnpmz5b2r {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h3a1 1 0 0 1 1 1v3H3V5a1 1 0 0 1 1-1h3V3a1 1 0 0 1 2 0ZM3 21V10h18v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1m9.707-1.293l3-3a.999.999 0 1 0-1.414-1.414L13 16.586V13a1 1 0 0 0-2 0v3.586l-1.293-1.293a.999.999 0 1 0-1.414 1.414l3 3a1 1 0 0 0 1.414 0");
}

</style>
