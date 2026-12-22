<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j5e-thl_o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-image-round" /></template>
<style>
.j5e-thl_o {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H9a4 4 0 0 0-4 4v10a4 4 0 0 0 4 4h6a4 4 0 0 0 4-4V9m-6-6l6 6m-6-6v4a2 2 0 0 0 2 2h4M5 17l2-2a1.414 1.414 0 0 1 2 0a1.414 1.414 0 0 0 2 0l1-1a2.83 2.83 0 0 1 4 0l3 3M8 9a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
