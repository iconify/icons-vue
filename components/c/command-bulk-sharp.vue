<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cz_kb-byh"/><path class="us44s88hp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:command-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.cz_kb-byh {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6 10a4 4 0 1 1 4-4v2h4V6a4 4 0 1 1 4 4h-2v4h2a4 4 0 1 1-4 4v-2h-4v2a4 4 0 1 1-4-4h2v-4Z");
}

.us44s88hp {
  d: path("M8 10H6a4 4 0 1 1 4-4v2h4V6a4 4 0 1 1 4 4h-2v4h2a4 4 0 1 1-4 4v-2h-4v2a4 4 0 1 1-4-4h2Zm2 0v4h4v-4Zm6-2h2a2 2 0 1 0-2-2Zm0 8v2a2 2 0 1 0 2-2Zm-8 0H6a2 2 0 1 0 2 2Zm0-8V6a2 2 0 1 0-2 2Z");
}

</style>
