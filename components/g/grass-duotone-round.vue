<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fcklrcw4d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:grass-duotone-round" /></template>
<style>
.fcklrcw4d {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 20q0-6-3-9m7 9c0-7-1-12-4-15m8 15c0-8 0-13 3-16m1 16c0-5 1-9 3-11M3 20h18");
}

</style>
