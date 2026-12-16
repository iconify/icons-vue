<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="ignp8n1is"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:scalingo" /></template>
<style>
.ignp8n1is {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M21.078 7.778c1.228-2.104 3.979-2.889 6.145-1.755c2.166 1.135 2.927 3.761 1.7 5.865l-8.311 14.24c-1.228 2.104-3.979 2.89-6.145 1.754s-2.927-3.76-1.7-5.865zm6.31 14.094c1.228-2.104 3.979-2.889 6.145-1.755c2.166 1.136 2.927 3.761 1.7 5.865l-8.311 14.24c-1.228 2.104-3.979 2.89-6.145 1.754s-2.928-3.76-1.7-5.865z");
}

</style>
