<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="j6qe6cc5r"/><path class="d8ucyfb6c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-pause-corner-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.d8ucyfb6c {
  d: path("M17 21a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0Zm4 0a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0Z");
}

.j6qe6cc5r {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M21 6v5a1 1 0 0 1-1 1h-4a2.99 2.99 0 0 0-3 3v5a1 1 0 0 1-1 1H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h12a3 3 0 0 1 3 3");
}

</style>
