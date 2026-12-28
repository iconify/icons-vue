<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gyhbz7bgb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:barrier-gate-sharp" /></template>
<style>
.gyhbz7bgb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3L7 3L7 21L3 21ZM1 21L9 21M7 8L22 8L22 13L7 13M10.65 13L13.15 8M15.65 13L18.15 8");
}

</style>
