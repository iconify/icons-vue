<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ps5dq2uoe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:transcript-sharp" /></template>
<style>
.ps5dq2uoe {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 2L21 2L21 22L7 22L7 11M3 2.5L3 7.5M7 1L7 9M11 2.5L11 7.5M10 14L16 14M10 18L18 18");
}

</style>
