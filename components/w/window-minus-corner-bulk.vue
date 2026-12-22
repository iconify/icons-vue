<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c6lmzcbix"/><path class="s3_hfh6db"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-minus-corner-bulk" /></template>
<style>
.c6lmzcbix {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5 3h14a3 3 0 0 1 3 3v7a1 1 0 0 1-1 1h-6a2.94 2.94 0 0 0-1.709.531a2.998 2.998 0 0 0-.281 4.72A1 1 0 0 1 12.347 21H5a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3");
}

.cuyn6tgcc {
  fill: currentColor;
}

.s3_hfh6db {
  d: path("M3 7h18a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2m18 9a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2Z");
}

</style>
