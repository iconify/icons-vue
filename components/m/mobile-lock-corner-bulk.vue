<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e11owycat"/><path class="ljt4mvgou"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-lock-corner-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.e11owycat {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M14 5v7.672a1 1 0 0 1-.167.553a5 5 0 0 0-.748 1.824c-.032.16-.101.31-.203.436A4 4 0 0 0 12 18v2q-.003.406.075.804A1 1 0 0 1 11.094 22H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6a3 3 0 0 1 3 3");
}

.ljt4mvgou {
  d: path("M15 16.267V16a3 3 0 1 1 6 0v.267A2 2 0 0 1 22 18v2a2 2 0 0 1-2 2h-4a2 2 0 0 1-2-2v-2c0-.715.38-1.376 1-1.733M17 16h2a1 1 0 0 0-2 0");
}

</style>
