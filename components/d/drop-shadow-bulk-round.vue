<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="x3_75kmnb"/><path class="fsutceb_q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:drop-shadow-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.fsutceb_q {
  d: path("M2 7a5 5 0 0 1 5-5h6a5 5 0 0 1 5 5v6a5 5 0 0 1-5 5H7a5 5 0 0 1-5-5Z");
}

.x3_75kmnb {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M17 6h2a3 3 0 0 1 3 3v8a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22H9a3 3 0 0 1-3-3v-2a1 1 0 0 1 1-1h6a3 3 0 0 0 3-3V7a1 1 0 0 1 1-1");
}

</style>
