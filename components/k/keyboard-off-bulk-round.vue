<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ma8a5jrdk"/><path class="y5txzdbfl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyboard-off-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ma8a5jrdk {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M21.103 17.86L7.243 4H17a5 5 0 0 1 5 5v6a5 5 0 0 1-.897 2.86m-2.4 1.843A5 5 0 0 1 17 20H7a5 5 0 0 1-5-5V9c0-1.576.737-3.057 1.999-4.001Z");
}

.y5txzdbfl {
  d: path("m2.707 2.293l19 19a.999.999 0 1 1-1.414 1.414L13.586 16H8a1 1 0 0 1 0-2h3.586L1.293 3.707a.999.999 0 1 1 1.414-1.414M15.01 8a1 1 0 0 1 0 2H15a1 1 0 0 1 0-2Zm3 0a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Zm-12 3a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2Zm12 0a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Z");
}

</style>
