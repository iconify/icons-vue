<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="diaj4z9yy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-tree" /></template>
<style>
.diaj4z9yy {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 20h18M3 20V6a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v14M7 8h2m-2 4h2m-1 4v4m9-9v3a2 2 0 1 0 4 0v-3a2 2 0 1 0-4 0m2 5v4");
}

</style>
