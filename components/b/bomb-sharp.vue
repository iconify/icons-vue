<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dkqqwvdtj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bomb-sharp" /></template>
<style>
.dkqqwvdtj {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M16 11a6.708 6.708 0 1 1-3-3l2-2l3 3Zm-9 3a3 3 0 0 1 3-3m6.5-3.5L19 5V3h2");
}

</style>
