<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k6tn1mb3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shield-check-sharp" /></template>
<style>
.k6tn1mb3d {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 3q4 3 8 3v4c0 5.5-3.5 9-8 11c-4.5-2-8-5.5-8-11V6q4 0 8-3m-3 9l2 2l4-4");
}

</style>
