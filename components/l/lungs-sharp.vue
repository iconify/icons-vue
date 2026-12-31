<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q2mymtbvg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lungs-sharp" /></template>
<style>
.q2mymtbvg {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9 8v10a3 3 0 0 1-6 0c0-5 1-9 3-11c1-1 3-1 3 1m6 0v10a3 3 0 0 0 6 0c0-5-1-9-3-11c-1-1-3-1-3 1m-3-5v6a3 3 0 0 1-3 3m3-3a3 3 0 0 0 3 3");
}

</style>
