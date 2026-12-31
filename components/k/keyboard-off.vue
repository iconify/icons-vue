<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cooyvhtvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyboard-off" /></template>
<style>
.cooyvhtvy {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M18 19H5a2 2 0 0 1-2-2V7a2 2 0 0 1 1.177-1.823M10 5h9a2 2 0 0 1 2 2v9M6 12h.01M15 9h.01M18 9h.01M18 12h.01M8 15h6M2 3l19 19");
}

</style>
