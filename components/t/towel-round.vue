<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nei5spblh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:towel-round" /></template>
<style>
.nei5spblh {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 5v11a4 4 0 0 0 4 4h2a4 4 0 0 0 4-4V5M3 3v4m18-4v4M3 5h18M7 12h10M7 16h10");
}

</style>
