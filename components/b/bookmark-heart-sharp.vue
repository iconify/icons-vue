<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="psemprbmg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:bookmark-heart-sharp" /></template>
<style>
.psemprbmg {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 2L20 2L20 22L12 18.4223L4 22L4 2ZM12 14C10.175 12.4846 8 11.1806 8 9.2361C8 8.0011 9.0745 7 10.4 7C11 7 11.537 7.2123 12 7.5833C12.463 7.2123 13 7 13.6 7C14.9255 7 16 8.0011 16 9.2361C16 11.1806 13.825 12.4846 12 14Z");
}

</style>
