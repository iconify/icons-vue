<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d3trwtxvg"/><path class="q2g7d7bxb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-minus-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.d3trwtxvg {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 2h18a1 1 0 0 1 1 1v10a1 1 0 0 1-1 1h-6a3 3 0 0 0-2.493 1.323a3.004 3.004 0 0 0 .993 4.282a1 1 0 0 1 .5.866V21a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1");
}

.q2g7d7bxb {
  d: path("M11 8a2 2 0 1 1 3.999-.001A2 2 0 0 1 11 8m-8.707 7.293l5-5a1 1 0 0 1 1.414 0l3.675 3.675a.999.999 0 1 1-1.414 1.414L8 12.414l-4.293 4.293a.999.999 0 1 1-1.414-1.414M15 16h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
