<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hdum3mb0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:man-round" /></template>
<style>
.hdum3mb0e {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 15v5a1 1 0 0 1-1 1h-2a1 1 0 0 1-1-1v-5H9a1 1 0 0 1-1-1v-1.5a2.5 2.5 0 0 1 2.5-2.5h3a2.5 2.5 0 0 1 2.5 2.5V14a1 1 0 0 1-1 1zM10 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0");
}

</style>
