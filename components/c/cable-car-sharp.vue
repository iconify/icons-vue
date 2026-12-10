<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="womo3tbsp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:cable-car-sharp" /></template>
<style>
.womo3tbsp {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M1.1961 7.1608L12 5L22.8167 2.9831M12 5L12 15M8 10L16 10C17.6569 10 19 11.3431 19 13L19 15L19 18C19 19.6569 17.6569 21 16 21L8 21C6.3431 21 5 19.6569 5 18L5 15L5 13C5 11.3431 6.3431 10 8 10ZM5 15L12 15L19 15");
}

</style>
