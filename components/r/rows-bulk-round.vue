<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sihc_gbrp"/><path class="c52ml3btz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rows-bulk-round" /></template>
<style>
.c52ml3btz {
  d: path("M7 3h10a4 4 0 0 1 0 8H7a4 4 0 0 1 0-8m0 6h10a2 2 0 1 0 0-4H7a2 2 0 1 0 0 4m0 4h10a4 4 0 0 1 0 8H7a4 4 0 0 1 0-8m0 6h10a2 2 0 1 0 0-4H7a2 2 0 1 0 0 4");
}

.cuyn6tgcc {
  fill: currentColor;
}

.sihc_gbrp {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 3h10a4 4 0 0 1 0 8H7a4 4 0 0 1 0-8m0 10h10a4 4 0 0 1 0 8H7a4 4 0 0 1 0-8");
}

</style>
