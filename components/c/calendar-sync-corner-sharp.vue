<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m1vqp8b6x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-sync-corner-sharp" /></template>
<style>
.m1vqp8b6x {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 21H4V5h16v4M4 9h16M8 3v2m8-2v2m5 15a3.605 3.605 0 0 1-6 0m2 0h-2v2m0-6a3.605 3.605 0 0 1 6 0m-2 0h2v-2");
}

</style>
