<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wvzs09tlv"/><path class="cjxs-8b7m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bank-bulk" /></template>
<style>
.cjxs-8b7m {
  d: path("M7 17a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0Zm4-6v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0m4 6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0Zm4-6v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0m2 9a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.wvzs09tlv {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M20 8H4a1.213 1.213 0 0 1-.492-2.32l7.274-3.233a3 3 0 0 1 2.436 0l7.274 3.233A1.212 1.212 0 0 1 20 8");
}

</style>
