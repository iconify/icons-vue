<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uq5y94-wx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:openrouter-sharp" /></template>
<style>
.uq5y94-wx {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9 6h9a3 3 0 0 1 3 3c0 2-2.4 3-6 3m0 0l6 6H9m-6-6a6 6 0 1 0 12 0a6 6 0 0 0-12 0");
}

</style>
