<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d65rs4zrx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:towel" /></template>
<style>
.d65rs4zrx {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 5v13a2 2 0 0 0 2 2h6a2 2 0 0 0 2-2V5M3 3v4m18-4v4M3 5h18M7 12h10M7 16h10");
}

</style>
