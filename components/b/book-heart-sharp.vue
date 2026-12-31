<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x3bo8551p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:book-heart-sharp" /></template>
<style>
.x3bo8551p {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M19 12L19 2L3 2L3 22M10 22L3 22L3 18L10 18M7 6L7 14M17 22C15.175 20.4846 13 19.1806 13 17.2361C13 16.0011 14.0745 15 15.4 15C16 15 16.537 15.2123 17 15.5833C17.463 15.2123 18 15 18.6 15C19.9255 15 21 16.0011 21 17.2361C21 19.1806 18.825 20.4846 17 22Z");
}

</style>
