<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fl98zhblv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:monitor-smartphone-sharp" /></template>
<style>
.fl98zhblv {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 14L2 14L2 2L18 2L18 7M10 14L10 18M7 18L13 18M16 10L22 10L22 22L16 22Z");
}

</style>
