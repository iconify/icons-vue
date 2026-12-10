<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="wtxs8ib0m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:rectangle-portrait-slash-multiple-20-regular" /></template>
<style>
.wtxs8ib0m {
  fill: currentColor;
  d: path("M14 3a3 3 0 0 1 3 3v9a3 3 0 0 1-3 3H8a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3zM6.967 16.71c.302.183.654.29 1.033.29h6a2 2 0 0 0 2-2V6a2 2 0 0 0-.262-.985zM8 4a2 2 0 0 0-2 2v9c0 .358.096.694.26.984L15.033 4.29A2 2 0 0 0 14 4zm3-3c1.126 0 2.164.372 3 1H8a4 4 0 0 0-4 4v9.999A4.98 4.98 0 0 1 3 13V6a5 5 0 0 1 5-5z");
}

</style>
