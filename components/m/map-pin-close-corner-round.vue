<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fa1yw0b0c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-close-corner-round" /></template>
<style>
.fa1yw0b0c {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.892 20.927C6.905 18.904 3 14.94 3 10a7 7 0 1 1 14 0q-.002.93-.175 1.811M8 9a2 2 0 1 0 3.999.001A2 2 0 0 0 8 9m8 7l4 4m0-4l-4 4");
}

</style>
