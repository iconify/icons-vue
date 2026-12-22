<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cu1i-h6mp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:eye-closed-duotone-sharp" /></template>
<style>
.cu1i-h6mp {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M21 8A9.75 9.75 0 0 1 3 8m3 4l-2 3m6-1l-1 3m5-3l1 3m3-5l2 3");
}

</style>
