<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kujic-bjk"/><path class="nxaj2po3n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:parallelogram-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.kujic-bjk {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m19.976 12.217l-1.826 8.217A2 2 0 0 1 16.198 22H4a1.8 1.8 0 0 1-1.759-2.193L5.85 3.566A2 2 0 0 1 7.802 2H20a1.8 1.8 0 0 1 1.759 2.193Z");
}

.nxaj2po3n {
  d: path("M18.15 20.434A2 2 0 0 1 16.198 22H4a1.8 1.8 0 0 1-1.759-2.193L5.85 3.566A2 2 0 0 1 7.802 2H20a1.8 1.8 0 0 1 1.759 2.193ZM19.753 4H7.802L4.247 20h11.951Z");
}

</style>
