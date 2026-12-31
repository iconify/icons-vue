<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bqo3mjyco"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bottle" /></template>
<style>
.bqo3mjyco {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 7V4a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v3c0 2 3 3 3 6v6a2 2 0 0 1-2 2H9a2 2 0 0 1-2-2v-6c0-3 3-4 3-6m0 0h4m-7 7h10");
}

</style>
