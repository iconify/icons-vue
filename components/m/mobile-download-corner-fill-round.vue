<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xieoo3qhm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-download-corner-fill-round" /></template>
<style>
.xieoo3qhm {
  fill: currentColor;
  d: path("M14 7v7.336c0 .265-.105.52-.293.707l-.832.832a3.01 3.01 0 0 0-.45 3.677a1 1 0 0 1-.215 1.282a5 5 0 0 1-1.502.866c-.547.2-1.125.301-1.708.3H7a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5h2a5 5 0 0 1 5 5m3.293 14.707l-3-3a1 1 0 0 1 1.414-1.414L17 18.586V15a1 1 0 0 1 2 0v3.586l1.293-1.293a.999.999 0 1 1 1.414 1.414l-3 3a1 1 0 0 1-1.414 0");
}

</style>
