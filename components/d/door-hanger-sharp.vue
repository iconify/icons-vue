<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ppkbugbad"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:door-hanger-sharp" /></template>
<style>
.ppkbugbad {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 9L6 8C6 4.6863 8.6863 2 12 2C15.3137 2 18 4.6863 18 8L18 10.4M18 10.4L18 22L6 22L6 14.4L18 10.4ZM9 17.8L15 17.8");
}

</style>
