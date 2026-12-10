<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cym_n0b1y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:mic-x" /></template>
<style>
.cym_n0b1y {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 5C6 3.3431 7.3431 2 9 2C10.6569 2 12 3.3431 12 5L12 11C12 12.6569 10.6569 14 9 14C7.3431 14 6 12.6569 6 11ZM15.9291 12C15.4439 15.3923 12.5265 18 9 18C5.134 18 2 14.866 2 11M9 18L9 22M5 22L13 22M16 2L22 8M22 2L16 8");
}

</style>
