<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h40_1n6zv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:diamond-dashed-check-duotone" /></template>
<style>
.h40_1n6zv {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10.5 3.5L11 3a1.414 1.414 0 0 1 2 0l.5.5m2.864 2.864l1.272 1.272M20.5 10.5l.5.5a1.414 1.414 0 0 1 0 2l-.5.5m-2.864 2.864l-1.272 1.272M13.5 20.5l-.5.5a1.414 1.414 0 0 1-2 0l-.5-.5m-2.864-2.864l-1.272-1.272M3.5 13.5L3 13a1.414 1.414 0 0 1 0-2l.5-.5m2.864-2.864l1.272-1.272M9 12l2 2l4-4");
}

</style>
