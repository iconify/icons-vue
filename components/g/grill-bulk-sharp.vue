<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wokt8t79t"/><path class="i5cs5qbbh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:grill-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.i5cs5qbbh {
  d: path("M9 5a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0Zm4 0a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0Zm4 0a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0Zm4 5H3a1 1 0 0 1 0-2h18a1 1 0 0 1 0 2M6.949 21.316a1.001 1.001 0 0 1-1.898-.632l2-6a1.001 1.001 0 0 1 1.898.632Zm12-.632a1.001 1.001 0 0 1-1.898.632l-2-6a1.001 1.001 0 0 1 1.898-.632Z");
}

.wokt8t79t {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 8h16a1 1 0 0 1 .992 1.124a9.062 9.062 0 0 1-17.984 0A.997.997 0 0 1 4 8");
}

</style>
