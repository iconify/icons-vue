<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m9mmu33-r"/><path class="h-x0ow4_p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tie-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.h-x0ow4_p {
  d: path("M10 6h4a1 1 0 0 1 0 2h-4a1 1 0 0 1 0-2");
}

.m9mmu33-r {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7.553 4.342A1.618 1.618 0 0 1 9 2h6a1.616 1.616 0 0 1 1.447 2.342L15.08 7.077l2.514 7.543a3 3 0 0 1-.553 2.882l-2.987 3.544a2.688 2.688 0 0 1-4.108 0l-2.987-3.544a3 3 0 0 1-.553-2.882L8.92 7.077Z");
}

</style>
