<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q5-o1tb3w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:car-door-rear-sharp" /></template>
<style>
.q5-o1tb3w {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 11L3 15C6.3137 15 9 17.6863 9 21L21 21L21 3L13.8209 3L3 11ZM3 11L21 11M10.5 15L15.5 15");
}

</style>
