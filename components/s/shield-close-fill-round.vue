<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="orr67ab0z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shield-close-fill-round" /></template>
<style>
.orr67ab0z {
  fill: currentColor;
  d: path("M21 7v3c-.001 5.712-3.495 9.647-8.594 11.914a1 1 0 0 1-.812 0C6.495 19.647 3.001 15.712 3 10V7a2 2 0 0 1 2-2c2.405-.001 4.569-1.235 6.349-2.759a1 1 0 0 1 1.302 0C14.431 3.765 16.595 4.999 19 5a2 2 0 0 1 2 2M10.707 9.293a.999.999 0 1 0-1.414 1.414L10.586 12l-1.293 1.293a.999.999 0 1 0 1.414 1.414L12 13.414l1.293 1.293a.999.999 0 1 0 1.414-1.414L13.414 12l1.293-1.293a.999.999 0 1 0-1.414-1.414L12 10.586Z");
}

</style>
