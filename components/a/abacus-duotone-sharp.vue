<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b_i84ylff"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:abacus-duotone-sharp" /></template>
<style>
.b_i84ylff {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 3v18M20 3v18M3 21h18M4 7h16M4 15h16M8 5v2m0 0v2m4-4v2m0 0v2m0 4v2m0 0v2m4-4v2m0 0v2");
}

</style>
