<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i3b8yi-zo"/><path class="nytcvxbzt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:captions-off-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.i3b8yi-zo {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m4 4l16 16H3a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1Zm18 13.757L8.243 4H21a1 1 0 0 1 1 1Z");
}

.nytcvxbzt {
  d: path("m2.707 1.293l20 20a.999.999 0 1 1-1.414 1.414L9.586 11H7a1 1 0 0 1 0-2h.586L1.293 2.707a.999.999 0 1 1 1.414-1.414M7 13h2a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2");
}

</style>
