<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="oxzvqnbwl"/><path class="l_ybogehq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pants-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.l_ybogehq {
  d: path("M6 6h12a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2");
}

.oxzvqnbwl {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5 5a3 3 0 0 1 3-3h8a3 3 0 0 1 3 3v1.929l1.707 11.95A2.736 2.736 0 0 1 18 22h-2.396a3 3 0 0 1-2.928-2.349L12 16.61l-.676 3.041A3 3 0 0 1 8.396 22H6a2.735 2.735 0 0 1-2.707-3.121L5 6.929Z");
}

</style>
