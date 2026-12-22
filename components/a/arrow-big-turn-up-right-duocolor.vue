<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t65qobbfp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:arrow-big-turn-up-right-duocolor" /></template>
<style>
.t65qobbfp {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 21c2-3 5-7 8-7h1a1 1 0 0 1 1 1v3c0 .369.631.369 1 0l6-6a1.414 1.414 0 0 0 0-2l-6-6c-.369-.369-1-.369-1 0v3a1 1 0 0 1-1 1h-1c-5 0-7 5-8 13");
}

</style>
