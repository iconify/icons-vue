<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lu_7d_vcm"/><path class="qn43zfb0s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-txt-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.lu_7d_vcm {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M13 2c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v2a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1Zm0 7h5l-5-5Z");
}

.qn43zfb0s {
  d: path("M19 10h-6a1 1 0 0 1-1-1V3a1.002 1.002 0 0 1 1.707-.707l6 6A1 1 0 0 1 19 10m-5-2h2.586L14 5.414Zm-7 8H6v5a1 1 0 0 1-2 0v-5H3a1 1 0 0 1 0-2h4a1 1 0 0 1 0 2m5 .197l1.168-1.752a1 1 0 0 1 1.664 1.11L13.202 18l1.63 2.445a1 1 0 0 1-1.664 1.11L12 19.803l-1.168 1.752a1 1 0 0 1-1.664-1.11L10.798 18l-1.63-2.445a1 1 0 0 1 1.664-1.11ZM21 16h-1v5a1 1 0 0 1-2 0v-5h-1a1 1 0 0 1 0-2h4a1 1 0 0 1 0 2");
}

</style>
