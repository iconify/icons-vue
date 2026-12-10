<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v631usbng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:windsock-sharp" /></template>
<style>
.v631usbng {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 23L3 11.1588L3 2.0012L9 2.7274L15 3.6137L21 4.5L21 8.5L15 9.3863L9 10.2726L3 11.1588M9 2.7274L9 10.2726M15 3.6137L15 9.3863");
}

</style>
