<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qyrp4mbxa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:coin-sharp" /></template>
<style>
.qyrp4mbxa {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.5 2C12.5376 2 15 6.4772 15 12C15 17.5228 12.5376 22 9.5 22C6.4624 22 4 17.5228 4 12C4 6.4772 6.4624 2 9.5 2ZM9.5 2L14.5 2C17.5376 2 20 6.4772 20 12C20 17.5228 17.5376 22 14.5 22L9.5 22");
}

</style>
