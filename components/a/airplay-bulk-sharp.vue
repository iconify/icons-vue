<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="n7mn0chmo"/><path class="z6pf7-bah"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:airplay-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.n7mn0chmo {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6 16H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v11a1 1 0 0 1-1 1h-3a1 1 0 0 1-.707-.293L12 10.414l-5.293 5.293A1 1 0 0 1 6 16m11 5H7a1.002 1.002 0 0 1-.707-1.707l5-5a1 1 0 0 1 1.414 0l5 5A1 1 0 0 1 17 21");
}

.z6pf7-bah {
  d: path("M3 16a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v11a1 1 0 0 1-1 1h-3a1 1 0 0 1 0-2h2V5H4v9h2a1 1 0 0 1 0 2Zm4 5a1.002 1.002 0 0 1-.707-1.707l5-5a1 1 0 0 1 1.414 0l5 5A1 1 0 0 1 17 21Zm7.586-2L12 16.414L9.414 19Z");
}

</style>
