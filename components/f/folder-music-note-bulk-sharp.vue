<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ub4z9ebsg"/><path class="n547-kyso"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-music-note-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.n547-kyso {
  d: path("M13 15a2 2 0 1 1-2-2v-3a1.002 1.002 0 0 1 1.316-.949l3 1a1.001 1.001 0 0 1-.632 1.898L13 11.387Z");
}

.ub4z9ebsg {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M10 3c.265 0 .52.105.707.293L12.414 5H21a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1Z");
}

</style>
