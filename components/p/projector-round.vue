<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t-9derboz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:projector-round" /></template>
<style>
.t-9derboz {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M18 8a3 3 0 0 1 3 3v3a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4v-2a4 4 0 0 1 4-4h3m-3 4v2m0 4l-1 2m11-2l1 2M10 8a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4 0h.01");
}

</style>
