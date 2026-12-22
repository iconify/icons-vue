<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lcz4gsbts"/><path class="aekro49_s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:paper-plane-clock-corner-bulk-sharp" /></template>
<style>
.aekro49_s {
  d: path("m6.293 7.293l1-1a.999.999 0 1 1 1.414 1.414l-1 1a.999.999 0 1 1-1.414-1.414M11 17v-.002a6 6 0 1 1 12-.004a6 6 0 0 1-12 .008Zm2.02.403a4 4 0 1 0 7.96-.806a4 4 0 0 0-7.96.806M19 18h-2a1 1 0 0 1-1-1v-2a1 1 0 0 1 2 0v1h1a1 1 0 0 1 0 2");
}

.cuyn6tgcc {
  fill: currentColor;
}

.lcz4gsbts {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M11.684 2.051a1.001 1.001 0 0 1 1.265 1.265l-3 9a1 1 0 0 1-1.843.131L6.255 8.745L2.553 6.894a1 1 0 0 1 .131-1.843Z");
}

</style>
