<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="o2xdivylz"/><path class="g6poiyb0s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shield-search-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.g6poiyb0s {
  d: path("m14.579 13.165l1.128 1.128a.999.999 0 1 1-1.414 1.414l-1.128-1.128a3.5 3.5 0 1 1 1.414-1.414M10 11.5a1.5 1.5 0 1 0 3.001-.001A1.5 1.5 0 0 0 10 11.5");
}

.o2xdivylz {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M21 6v4c-.001 5.712-3.495 9.647-8.594 11.914a1 1 0 0 1-.812 0C6.495 19.647 3.001 15.712 3 10V6a1 1 0 0 1 1-1c2.738-.001 5.246-1.185 7.4-2.8a1 1 0 0 1 1.2 0C14.754 3.815 17.262 4.999 20 5a1 1 0 0 1 1 1");
}

</style>
