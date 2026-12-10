<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yk8z4wbvo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:flag-hill-sharp" /></template>
<style>
.yk8z4wbvo {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 21C5.0144 15.6667 8.3477 13 12 13C15.6523 13 18.9856 15.6667 22 21ZM12 3L21 6L12 9L12 3ZM12 3L12 13");
}

</style>
