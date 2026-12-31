<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ao5hyzbfu"/><path class="xdhym7rvq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bottle-bulk-sharp" /></template>
<style>
.ao5hyzbfu {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 7V3a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v4c0 .591.656 1.279 1.028 1.707c.22.254.441.508.648.773C17.492 10.523 18 11.643 18 13v8a1 1 0 0 1-1 1H7a1 1 0 0 1-1-1v-8c0-1.357.508-2.477 1.324-3.52c.207-.265.428-.519.648-.773C8.344 8.279 9 7.591 9 7");
}

.cuyn6tgcc {
  fill: currentColor;
}

.xdhym7rvq {
  d: path("M14 6a1 1 0 0 1 0 2h-4a1 1 0 0 1 0-2Zm3 7a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2Z");
}

</style>
