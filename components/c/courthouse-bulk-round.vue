<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mq1u2hp_p"/><path class="wb6nj-7ti"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:courthouse-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.mq1u2hp_p {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5 8a1.424 1.424 0 0 1-.579-2.726l5.548-2.466a5 5 0 0 1 4.062 0l5.548 2.466A1.424 1.424 0 0 1 19 8h-1v8a2 2 0 0 1 2 2v3a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1v-3a2 2 0 0 1 2-2V8Z");
}

.wb6nj-7ti {
  d: path("M8 17a1 1 0 0 1-2 0V7a1 1 0 0 1 2 0Zm5 0a1 1 0 0 1-2 0V7a1 1 0 0 1 2 0Zm5 0a1 1 0 0 1-2 0V7a1 1 0 0 1 2 0Zm3 5H3a1 1 0 0 1 0-2h18a1 1 0 0 1 0 2");
}

</style>
