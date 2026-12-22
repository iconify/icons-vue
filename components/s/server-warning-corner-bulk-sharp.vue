<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jd89shbir"/><path class="f8fupobzd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-warning-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.f8fupobzd {
  d: path("M7 8a1 1 0 1 1 0-2a1 1 0 0 1 0 2m12 10a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0ZM7 18a1 1 0 1 1 0-2a1 1 0 0 1 0 2m11.01 2a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Z");
}

.jd89shbir {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 3h18a1 1 0 0 1 1 1v6a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1m12 12v5a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-6a1 1 0 0 1 1-1h11.121a1 1 0 0 1 .969 1.249A3 3 0 0 0 15 15");
}

</style>
