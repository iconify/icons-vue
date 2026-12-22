<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="td7ansb_w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-check-corner-sharp" /></template>
<style>
.td7ansb_w {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.716 20.806C6.754 18.749 3 14.844 3 10a7 7 0 1 1 14 0c0 .919-.135 1.804-.374 2.649M8 9a2 2 0 1 0 3.999.001A2 2 0 0 0 8 9m7 9l2 2l4-4");
}

</style>
