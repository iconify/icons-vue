<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="alds2yb4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:skiing-sharp" /></template>
<style>
.alds2yb4f {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m12 9l-5 3l4 2l-2 3m3-8l4 3M3 15l15 5c1.5.5 3 0 3-2M4 5l8 4m2-4a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
