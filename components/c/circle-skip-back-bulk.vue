<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="riis51qtn"/><path class="qx0qfrb3y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-skip-back-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.qx0qfrb3y {
  d: path("M13.586 8.586A2 2 0 0 1 17 10v4a2 2 0 0 1-3.414 1.414l-2-2a2 2 0 0 1 0-2.828ZM9 9v6a1 1 0 0 1-2 0V9a1 1 0 0 1 2 0m6 1l-2 2l2 2Z");
}

.riis51qtn {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12");
}

</style>
