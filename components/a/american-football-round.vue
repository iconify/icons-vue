<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w7yewfbag"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:american-football-round" /></template>
<style>
.w7yewfbag {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 3h4a3 3 0 0 1 3 3v4c0 6.075-4.925 11-11 11H6a3 3 0 0 1-3-3v-4C3 7.925 7.925 3 14 3m0 0l7 7M3 14l7 7m-1-6l6-6m-6 3l3 3m0-6l3 3");
}

</style>
