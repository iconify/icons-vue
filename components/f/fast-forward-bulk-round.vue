<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c3fy74bde"/><path class="l-bjn0b5o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:fast-forward-bulk-round" /></template>
<style>
.c3fy74bde {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6.543 6.428L11 9.101V9a3 3 0 0 1 4.543-2.572l5 3a2.998 2.998 0 0 1 0 5.144l-5 3A2.998 2.998 0 0 1 11 15v-.101l-4.457 2.673A2.998 2.998 0 0 1 2 15V9a3 3 0 0 1 4.543-2.572");
}

.cuyn6tgcc {
  fill: currentColor;
}

.l-bjn0b5o {
  d: path("M6.543 6.428L11 9.101V9a3 3 0 0 1 4.543-2.572l5 3a2.998 2.998 0 0 1 0 5.144l-5 3A2.998 2.998 0 0 1 11 15v-.101l-4.457 2.673A2.998 2.998 0 0 1 2 15V9a3 3 0 0 1 4.543-2.572m3.971 4.715l-5-3A.997.997 0 0 0 4 9v6a1 1 0 0 0 1.514.857l5-3a.997.997 0 0 0 0-1.714M13 15a1 1 0 0 0 1.514.857l5-3a.997.997 0 0 0 0-1.714l-5-3A.997.997 0 0 0 13 9Z");
}

</style>
