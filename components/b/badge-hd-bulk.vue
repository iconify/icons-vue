<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="trdjr4bpx"/><path class="y57g-yovh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:badge-hd-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.trdjr4bpx {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 7a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Z");
}

.y57g-yovh {
  d: path("M7 15a1 1 0 0 1-2 0V9a1 1 0 0 1 2 0v2h2V9a1 1 0 0 1 2 0v6a1 1 0 0 1-2 0v-2H7Zm6 0V9a1 1 0 0 1 1-1h1a4 4 0 0 1 0 8h-1a1 1 0 0 1-1-1m2-1a2 2 0 1 0 0-4Z");
}

</style>
