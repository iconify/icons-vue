<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vdl5iacxt"/><path class="qb3uprb8d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shorts-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.qb3uprb8d {
  d: path("M6 8h12a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2");
}

.vdl5iacxt {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5 7a3 3 0 0 1 3-3h8a3 3 0 0 1 3 3v1.853l2.383 7.944A2.486 2.486 0 0 1 19 20h-3.646a3 3 0 0 1-2.785-1.886L12 16.693l-.569 1.421A3 3 0 0 1 8.646 20H5a2.488 2.488 0 0 1-2.383-3.203L5 8.853Z");
}

</style>
