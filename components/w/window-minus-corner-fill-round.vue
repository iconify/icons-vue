<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xkv4hrb8a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-minus-corner-fill-round" /></template>
<style>
.xkv4hrb8a {
  fill: currentColor;
  d: path("M2 16V8a5 5 0 0 1 5-5h10a5 5 0 0 1 5 5v5a1 1 0 0 1-2 0V9H4v7a3 3 0 0 0 3 3h4.535a1 1 0 0 1 0 2H7a5 5 0 0 1-5-5m13 0h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
