<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="li5f8kboo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:search-chart-fill-round" /></template>
<style>
.li5f8kboo {
  fill: currentColor;
  d: path("m16.321 14.906l5.386 5.387a.999.999 0 1 1-1.414 1.414l-5.387-5.386A8.002 8.002 0 0 1 4.343 4.343a8 8 0 0 1 11.978 10.563M6.293 11.293a.999.999 0 1 0 1.414 1.414L9 11.414l.586.586a1.722 1.722 0 0 0 2.756-.447l1.552-3.106a1 1 0 1 0-1.788-.894l-1.38 2.759l-.312-.312a2 2 0 0 0-2.828 0Z");
}

</style>
