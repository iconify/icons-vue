<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="t58g47blw"/><path class="pteh9ybqy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:columns-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.pteh9ybqy {
  d: path("M3 7a4 4 0 0 1 8 0v10a4 4 0 0 1-8 0Zm10 0a4 4 0 0 1 8 0v10a4 4 0 0 1-8 0ZM5 7v10a2 2 0 1 0 4 0V7a2 2 0 1 0-4 0m10 0v10a2 2 0 1 0 4 0V7a2 2 0 1 0-4 0");
}

.t58g47blw {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 7a4 4 0 0 1 8 0v10a4 4 0 0 1-8 0Zm10 0a4 4 0 0 1 8 0v10a4 4 0 0 1-8 0Z");
}

</style>
