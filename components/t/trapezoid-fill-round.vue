<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d_be1hn4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:trapezoid-fill-round" /></template>
<style>
.d_be1hn4t {
  fill: currentColor;
  d: path("M19.651 5.676A3 3 0 0 1 22 8.604v6.792a3 3 0 0 1-2.349 2.928L5.169 21.542A2.604 2.604 0 0 1 2 19V5a2.604 2.604 0 0 1 3.169-2.542Z");
}

</style>
