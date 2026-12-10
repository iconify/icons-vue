<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ji_0c1bmn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:car-battery-sharp" /></template>
<style>
.ji_0c1bmn {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 8L22 8L22 20L2 20ZM6 8L6 4L10 4L10 8M14 8L14 4L18 4L18 8M8 11L8 17M5 14L11 14M13 14L19 14");
}

</style>
