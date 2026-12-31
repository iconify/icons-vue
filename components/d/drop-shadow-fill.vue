<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w9ucyqb_i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:drop-shadow-fill" /></template>
<style>
.w9ucyqb_i {
  fill: currentColor;
  d: path("M2 5a3 3 0 0 1 3-3h10a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Zm20 3v11a3 3 0 0 1-3 3H8a2 2 0 0 1-2-2a.997.997 0 0 1 1-1h8a4 4 0 0 0 4-4V7a1 1 0 0 1 1-1a2 2 0 0 1 2 2");
}

</style>
