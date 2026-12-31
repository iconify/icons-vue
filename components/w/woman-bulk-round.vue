<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="iif7t5bhh"/><path class="cu0a30bpg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:woman-bulk-round" /></template>
<style>
.cu0a30bpg {
  d: path("M9 5a3 3 0 1 1 6 0a3 3 0 0 1-6 0");
}

.cuyn6tgcc {
  fill: currentColor;
}

.iif7t5bhh {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 5a3 3 0 1 1 6 0a3 3 0 0 1-6 0M8 18a1.582 1.582 0 0 1-1.372-2.364l3.216-5.628A2 2 0 0 1 11.58 9h.84a2 2 0 0 1 1.736 1.008l3.216 5.628A1.578 1.578 0 0 1 16 18h-1v2a2 2 0 0 1-2 2h-2a2 2 0 0 1-2-2v-2Z");
}

</style>
