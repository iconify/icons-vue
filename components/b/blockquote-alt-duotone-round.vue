<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nut13gi3v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:blockquote-alt-duotone-round" /></template>
<style>
.nut13gi3v {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M15 7h6m-6 4h6M3 15h18M3 19h18M3 9h1a1 1 0 1 1-1 1V7a2 2 0 0 1 2-2m4 4h1a1 1 0 1 1-1 1V7a2 2 0 0 1 2-2");
}

</style>
