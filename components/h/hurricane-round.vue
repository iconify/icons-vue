<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jb5d5tbvi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hurricane-round" /></template>
<style>
.jb5d5tbvi {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 12a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4 0h.01M8 12c0-5 3-9 7-9c2 0 3.7.8 5 2m-4 7c0 5-3 9-7 9c-2 0-3.7-.8-5-2");
}

</style>
