<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a2kbu5x8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ring-round" /></template>
<style>
.a2kbu5x8h {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 15a6 6 0 1 0 12 0a6 6 0 0 0-12 0m6-6L7.78 5.625a.895.895 0 0 1-.073-1.332l1-1A1 1 0 0 1 9.414 3h5.172a1 1 0 0 1 .707.293l1 1a.895.895 0 0 1-.074 1.332z");
}

</style>
