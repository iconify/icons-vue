<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="w64waac9z"/><path class="p00ho5-jn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ratio-21-9-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.p00ho5-jn {
  d: path("M2 8a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v8a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Zm2 7h16V9H4Z");
}

.w64waac9z {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 8a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v8a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Z");
}

</style>
