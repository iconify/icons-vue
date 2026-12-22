<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aa8lbwb-i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:filter-duocolor" /></template>
<style>
.aa8lbwb-i {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h7a1 1 0 0 1 1 1v.586a1 1 0 0 1-.293.707l-5.414 5.414a1 1 0 0 0-.293.707v4.968a1 1 0 0 1-.553.894l-2.553 1.277A.618.618 0 0 1 10 19v-6.586a1 1 0 0 0-.293-.707L4.293 6.293A1 1 0 0 1 4 5.586V5a1 1 0 0 1 1-1z");
}

</style>
