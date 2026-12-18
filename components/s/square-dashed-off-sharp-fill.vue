<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rh36srb2b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:square-dashed-off-sharp-fill" /></template>
<style>
.rh36srb2b {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.5 3L14.5 3M17 3L21 3L21 7M21 9.5L21 14.5M14.5 21L9.5 21M7 21L3 21L3 17M3 14.5L3 9.5M1.7071 1.7071L22.2929 22.2929");
}

</style>
