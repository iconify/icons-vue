<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dh2n20bno"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:terrain-sharp" /></template>
<style>
.dh2n20bno {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 11.2L8.5 3L12.4 8L15 5L22 11.2L22 16.12L12 21L2 16.12L2 11.2ZM2 11.2L12 16.2L22 11.2M12 16.2L12 21");
}

</style>
