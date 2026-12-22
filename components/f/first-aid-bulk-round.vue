<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="x0lddg6ju"/><path class="cws8v4b_a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:first-aid-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.cws8v4b_a {
  d: path("M16 8h2a4 4 0 0 1 0 8h-2v2a4 4 0 0 1-8 0v-2H6a4 4 0 0 1 0-8h2V6a4 4 0 0 1 8 0Zm-2 1V6a2 2 0 1 0-4 0v3a1 1 0 0 1-1 1H6a2 2 0 1 0 0 4h3a1 1 0 0 1 1 1v3a2 2 0 1 0 4 0v-3a1 1 0 0 1 1-1h3a2 2 0 1 0 0-4h-3a1 1 0 0 1-1-1");
}

.x0lddg6ju {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M16 8h2a4 4 0 0 1 0 8h-2v2a4 4 0 0 1-8 0v-2H6a4 4 0 0 1 0-8h2V6a4 4 0 0 1 8 0Z");
}

</style>
