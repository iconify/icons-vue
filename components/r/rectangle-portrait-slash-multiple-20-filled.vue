<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="vn5dqpbze"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:rectangle-portrait-slash-multiple-20-filled" /></template>
<style>
.vn5dqpbze {
  fill: currentColor;
  d: path("M16.373 4.169A2.98 2.98 0 0 1 17 6v9a3 3 0 0 1-3 3H8c-.604 0-1.165-.18-1.636-.487zM14 3c.604 0 1.164.18 1.635.486L5.626 16.83A3 3 0 0 1 5 15V6a3 3 0 0 1 3-3zm-3-2c1.126 0 2.164.372 3 1H8a4 4 0 0 0-4 4v9.999A4.98 4.98 0 0 1 3 13V6a5 5 0 0 1 5-5z");
}

</style>
