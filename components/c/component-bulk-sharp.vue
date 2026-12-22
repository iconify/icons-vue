<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pcuuz0o9m"/><path class="d_rzfw6kk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:component-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.d_rzfw6kk {
  d: path("m14.707 3.293l2 2a1 1 0 0 1 0 1.414l-4 4a1 1 0 0 1-1.414 0l-4-4a.997.997 0 0 1 0-1.414l4-4a1 1 0 0 1 1.414 0Zm-1.414 1.414L12 3.414L9.414 6L12 8.586L14.586 6ZM6.707 7.293l4 4a1 1 0 0 1 0 1.414l-4 4a1 1 0 0 1-1.414 0l-4-4a1 1 0 0 1 0-1.414l4-4a.997.997 0 0 1 1.414 0m16 4a1 1 0 0 1 0 1.414l-4 4a1 1 0 0 1-1.414 0l-4-4a1 1 0 0 1 0-1.414l4-4a1 1 0 0 1 1.414 0ZM3.414 12L6 14.586L8.586 12L6 9.414ZM18 9.414L15.414 12L18 14.586L20.586 12Zm-3.293 5.879l2 2a1 1 0 0 1 0 1.414l-4 4a1 1 0 0 1-1.414 0l-4-4a1 1 0 0 1 0-1.414l4-4a1 1 0 0 1 1.414 0Zm-1.414 1.414L12 15.414L9.414 18L12 20.586L14.586 18Z");
}

.pcuuz0o9m {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m14.707 3.293l2 2a1 1 0 0 1 0 1.414l-4 4a1 1 0 0 1-1.414 0l-4-4a.997.997 0 0 1 0-1.414l4-4a1 1 0 0 1 1.414 0Zm-8 4l4 4a1 1 0 0 1 0 1.414l-4 4a1 1 0 0 1-1.414 0l-4-4a1 1 0 0 1 0-1.414l4-4a.997.997 0 0 1 1.414 0m12 0l4 4a1 1 0 0 1 0 1.414l-4 4a1 1 0 0 1-1.414 0l-4-4a1 1 0 0 1 0-1.414l4-4a1 1 0 0 1 1.414 0m-4 8l2 2a1 1 0 0 1 0 1.414l-4 4a1 1 0 0 1-1.414 0l-4-4a1 1 0 0 1 0-1.414l4-4a1 1 0 0 1 1.414 0Z");
}

</style>
