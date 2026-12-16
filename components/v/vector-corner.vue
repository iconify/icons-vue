<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="azk8w22is"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-corner" /></template>
<style>
.azk8w22is {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 5L14 5C14.5523 5 15 5.4477 15 6L15 10C15 10.5523 14.5523 11 14 11L10 11C9.4477 11 9 10.5523 9 10L9 6C9 5.4477 9.4477 5 10 5ZM9 10L2 19M15 10L22 19");
}

</style>
