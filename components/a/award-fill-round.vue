<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ge5_uvjkb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:award-fill-round" /></template>
<style>
.ge5_uvjkb {
  fill: currentColor;
  d: path("m15.14 15.258l1.176 3.528A1.83 1.83 0 0 1 13.764 21l-1.317-.658a1 1 0 0 0-.894 0L10.236 21a1.83 1.83 0 0 1-2.552-2.214l1.176-3.528A7.003 7.003 0 0 1 12 2a7.002 7.002 0 0 1 3.14 13.258");
}

</style>
