<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uq5r2pjip"/><path class="ze5g_7b4r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cabin-alt-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.uq5r2pjip {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m13.993 3.434l7.671 6.819a1 1 0 0 1 .334.688a1 1 0 0 1-.251.723l-.013.015a1 1 0 0 1-1.412.083L20 11.476V19a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3v-7.524l-.322.286a1 1 0 0 1-1.412-.083l-.013-.015a1 1 0 0 1 .083-1.411l2-1.778v-.001l5.671-5.04a3 3 0 0 1 3.986 0");
}

.ze5g_7b4r {
  d: path("M16 3a1 1 0 0 1 2 0v4.444a1 1 0 1 1-2 0Zm3 7a1 1 0 0 1 0 2H5a1 1 0 0 1 0-2ZM9 17a2 2 0 0 1 2-2h2a2 2 0 0 1 2 2v4a1 1 0 0 1-2 0v-4h-2v4a1 1 0 0 1-2 0Z");
}

</style>
