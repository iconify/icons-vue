<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="poq1jdrfl"/><path class="bzjgh671m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:boolean-exclude-bulk" /></template>
<style>
.bzjgh671m {
  d: path("M16 10v4a2 2 0 0 1-2 2h-4v4h10V10Zm-6 4h4v-4h-4Zm6-6h4a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H10a2 2 0 0 1-2-2v-4H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2Zm-2 0V4H4v10h4v-4a2 2 0 0 1 2-2Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.poq1jdrfl {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 16a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v4h4a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H10a2 2 0 0 1-2-2v-4Zm6-6v4h4v-4Z");
}

</style>
