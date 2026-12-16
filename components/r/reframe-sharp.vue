<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ejr8_8dba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:reframe-sharp" /></template>
<style>
.ejr8_8dba {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 3L16 3L16 21L8 21L8 3ZM5 6L2 6L2 8.5M2 10.5L2 13.5M2 15.5L2 18L5 18M19 6L22 6L22 8.5M22 10.5L22 13.5M22 15.5L22 18L19 18");
}

</style>
