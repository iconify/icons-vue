<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="n2277bc1u"/><path class="m8ugiopln"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mcp-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.m8ugiopln {
  d: path("M10.639 3.182a3.998 3.998 0 0 1 6.82 3.079a4 4 0 0 1 3.079 6.82l-6.081 6.081l1.131 1.132a1 1 0 0 1-1.414 1.414l-1.131-1.13a2.003 2.003 0 0 1 0-2.83l6.081-6.081a2 2 0 1 0-2.829-2.828l-6.222 6.222a.999.999 0 1 1-1.414-1.414l6.222-6.222a2 2 0 0 0-2.828-2.829l-8.061 8.061a.999.999 0 1 1-1.414-1.414Z");
}

.n2277bc1u {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M12.194 17.182a4 4 0 0 1-5.656 0a4 4 0 0 1 0-5.656l6.222-6.223a1 1 0 1 1 1.414 1.414L7.952 12.94a2 2 0 1 0 2.828 2.828l6.223-6.222a.999.999 0 1 1 1.414 1.414Z");
}

</style>
