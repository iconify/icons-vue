<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vk4vn0b8o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-star-corner-sharp" /></template>
<style>
.vk4vn0b8o {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10.49 20H4V4h16v7.428M18 15.3l.9 1.8l2.1.3l-1.5 1.5l.3 1.8l-1.8-.9l-1.8.9l.3-1.8l-1.5-1.5l2.1-.3Z");
}

</style>
