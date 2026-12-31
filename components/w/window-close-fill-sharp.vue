<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qihn6aclk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-close-fill-sharp" /></template>
<style>
.qihn6aclk {
  fill: currentColor;
  d: path("M22 7H2V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1Zm0 2v11a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V9Zm-8.586 6l1.293-1.293a.999.999 0 1 0-1.414-1.414L12 13.586l-1.293-1.293a.999.999 0 1 0-1.414 1.414L10.586 15l-1.293 1.293a.999.999 0 1 0 1.414 1.414L12 16.414l1.293 1.293a.999.999 0 1 0 1.414-1.414Z");
}

</style>
