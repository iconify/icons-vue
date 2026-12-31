<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p1-k2lbgc"/><path class="gc5sgemzv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ruler-triangle-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.gc5sgemzv {
  d: path("M5 8a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm2 6H3a1 1 0 0 1 0-2h4a1 1 0 0 1 0 2m-2 2a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Z");
}

.p1-k2lbgc {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M22.707 20.293A1 1 0 0 1 22 22H3a1 1 0 0 1-1-1V2a1.002 1.002 0 0 1 1.707-.707Z");
}

</style>
