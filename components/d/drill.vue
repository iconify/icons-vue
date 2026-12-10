<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hh677-eth"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:drill" /></template>
<style>
.hh677-eth {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 2L14 2C14.5523 2 15 2.4477 15 3L15 9C15 9.5523 14.5523 10 14 10L6 10C3.7909 10 2 8.2091 2 6C2 3.7909 3.7909 2 6 2M15 3.5L18 3.5C18.5523 3.5 19 3.9477 19 4.5L19 7.5C19 8.0523 18.5523 8.5 18 8.5L15 8.5M19 6L22 6M7 10L5.4056 17.1746C5.1975 18.1114 5.9103 19 6.8699 19L8.6574 19C9.4218 19 10.0639 18.4253 10.1483 17.6656L11 10M10.5556 14L13 14M7.5 19C7.5 21 6 22 4 22L2 22");
}

</style>
