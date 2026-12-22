<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mdl4e0bmo"/><path class="q3vjpvb8x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-check-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.mdl4e0bmo {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6 3h12a4 4 0 0 1 0 8H6a4 4 0 0 1 0-8m5.53 18H6a4 4 0 0 1 0-8h6.355a1 1 0 0 1 1 1v1a1 1 0 0 1-.342.753a2.96 2.96 0 0 0-.978 1.759a3 3 0 0 0 .361 1.989A1 1 0 0 1 11.53 21");
}

.q3vjpvb8x {
  d: path("M7 8a1 1 0 1 1 0-2a1 1 0 0 1 0 2m10 10.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414ZM7 18a1 1 0 1 1 0-2a1 1 0 0 1 0 2");
}

</style>
