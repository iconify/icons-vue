<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="onzt93b3m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-point-plus-sharp" /></template>
<style>
.onzt93b3m {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 7L14 7L14 13L8 13L8 7ZM2 19L2 18C2 14 4.5 10 8 10M14 10C18 10 22 8 22 4L22 3M19 13L19 21M15 17L23 17");
}

</style>
