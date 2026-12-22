<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mlzr9ubzs"/><path class="llforacmm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:caret-right-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.llforacmm {
  d: path("M9 9a1.416 1.416 0 0 1 2.414-1L14 10.586a2 2 0 0 1 0 2.828L11.414 16A1.416 1.416 0 0 1 9 15Zm2 4.586L12.586 12L11 10.414Z");
}

.mlzr9ubzs {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 15V9a1.416 1.416 0 0 1 2.414-1L14 10.586a2 2 0 0 1 0 2.828L11.414 16A1.416 1.416 0 0 1 9 15");
}

</style>
