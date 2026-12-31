<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wfep98o7r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:key-clock-corner-sharp" /></template>
<style>
.wfep98o7r {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.25 10.5a3.536 3.536 0 1 0-5 5a3.536 3.536 0 0 0 5-5m0 0l7.5-7.5m-2.66 2.66l2.5 2.5M15.5 4.25l2.5 2.5M14 18a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4-1v1h1");
}

</style>
