<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zr5l4xb9w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:banana-sharp" /></template>
<style>
.zr5l4xb9w {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 3h4v2q3 3 3 6c0 6.5-4 10-10 10c-3.5 0-6.5-1-8-3l1-3c6 .5 10-2.5 10-7Zm4 8a7 7 0 0 1-7 7");
}

</style>
