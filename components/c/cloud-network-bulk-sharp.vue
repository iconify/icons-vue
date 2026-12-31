<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fiv7o8s6f"/><path class="hzvh54h2s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-network-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.fiv7o8s6f {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M8.667 12a3.668 3.668 0 0 1-.7-7.267A4.7 4.7 0 0 1 9.88 2.662a4.84 4.84 0 0 1 3.102-.568c2.138.322 3.657 1.935 3.959 4.057A3 3 0 0 1 16 12Z");
}

.hzvh54h2s {
  d: path("M13 11v3h6a1 1 0 0 1 1 1v3.267a2.001 2.001 0 1 1-2 0V16h-5v2.267a2.001 2.001 0 1 1-2 0V16H6v2.267a2.001 2.001 0 1 1-2 0V15a1 1 0 0 1 1-1h6v-3a1 1 0 0 1 2 0");
}

</style>
