<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kt-ci6drl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-shield-corner-sharp" /></template>
<style>
.kt-ci6drl {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.567 21H4V10l8-7l7.598 6.648M18 15q1.5 1 3 1v1c0 2-1.25 3.25-3 4c-1.75-.75-3-2-3-4v-1q1.5 0 3-1");
}

</style>
