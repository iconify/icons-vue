<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qw4pjt4wp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:arrow-big-turn-up-left-duocolor-round" /></template>
<style>
.qw4pjt4wp {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M21 21c-2-3-5-7-8-7a2 2 0 0 0-2 2v1c0 .738-.631 1.369-1 1l-6-6a1.414 1.414 0 0 1 0-2l6-6c.369-.369 1 .262 1 1v1a2 2 0 0 0 2 2c5 0 7 5 8 13");
}

</style>
