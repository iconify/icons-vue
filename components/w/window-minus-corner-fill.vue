<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w1zzcsbfp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-minus-corner-fill" /></template>
<style>
.w1zzcsbfp {
  fill: currentColor;
  d: path("M2 18V6a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v7a1 1 0 0 1-2 0V9H4v9a1 1 0 0 0 1 1h6.535a1 1 0 0 1 0 2H5a3 3 0 0 1-3-3m13-2h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
