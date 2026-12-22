<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kh1mksdny"/><path class="c0abbbbwx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-pause-corner-bulk-sharp" /></template>
<style>
.c0abbbbwx {
  d: path("M2 21a7 7 0 0 1 3.267-5.921a6.99 6.99 0 0 1 6.747-.398a1 1 0 0 1-.862 1.804a4.99 4.99 0 0 0-5.688.979A4.97 4.97 0 0 0 4 21a1 1 0 0 1-2 0m15-6v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0m4 0v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0");
}

.cuyn6tgcc {
  fill: currentColor;
}

.kh1mksdny {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 7a5 5 0 1 1 10.001.001A5 5 0 0 1 4 7m8 15H3a1 1 0 0 1-1-1a7 7 0 0 1 .937-3.498a7.006 7.006 0 0 1 9.561-2.569A1 1 0 0 1 13 15.8V21a1 1 0 0 1-1 1");
}

</style>
