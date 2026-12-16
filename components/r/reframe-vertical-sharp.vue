<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p7ovprb7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:reframe-vertical-sharp" /></template>
<style>
.p7ovprb7b {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 8L3 16L21 16L21 8L3 8ZM6 5L6 2L8.5 2M10.5 2L13.5 2M15.5 2L18 2L18 5M6 19L6 22L8.5 22M10.5 22L13.5 22M15.5 22L18 22L18 19");
}

</style>
