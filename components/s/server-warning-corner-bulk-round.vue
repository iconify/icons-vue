<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fwmm4e5hm"/><path class="f8fupobzd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-warning-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.f8fupobzd {
  d: path("M7 8a1 1 0 1 1 0-2a1 1 0 0 1 0 2m12 10a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0ZM7 18a1 1 0 1 1 0-2a1 1 0 0 1 0 2m11.01 2a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Z");
}

.fwmm4e5hm {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6 3h12a4 4 0 0 1 0 8H6a4 4 0 0 1 0-8m9 12v5a1 1 0 0 1-1 1H6a4 4 0 0 1 0-8h8.121a1 1 0 0 1 .969 1.249A3 3 0 0 0 15 15");
}

</style>
