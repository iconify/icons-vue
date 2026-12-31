<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x4wz-vbkq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:table-tennis-round" /></template>
<style>
.x4wz-vbkq {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 16a6.708 6.708 0 1 1 3-3l4.293 4.293a1 1 0 0 1 0 1.414l-1.586 1.586a1 1 0 0 1-1.414 0zm3-9l-9 9M19 4a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
