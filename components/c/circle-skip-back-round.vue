<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gu7qi2b6t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-skip-back-round" /></template>
<style>
.gu7qi2b6t {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 12a9 9 0 1 0 18 0a9 9 0 0 0-18 0m10.252-2.332l-1 1.5a1.5 1.5 0 0 0 0 1.664l1 1.5c.823 1.235 2.748.652 2.748-.832v-3c0-1.484-1.925-2.067-2.748-.832M8 9v6");
}

</style>
