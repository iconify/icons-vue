<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s3sadwbrz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloche-round" /></template>
<style>
.s3sadwbrz {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 17v-2a8 8 0 1 1 16 0v2Zm6-12a2 2 0 1 0 4 0a2 2 0 0 0-4 0m3 6a4.12 4.12 0 0 1 3 3M3 21h18");
}

</style>
