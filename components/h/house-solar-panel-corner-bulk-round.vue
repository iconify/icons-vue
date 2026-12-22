<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="drs2kkb8b"/><path class="ghza94bcq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-solar-panel-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.drs2kkb8b {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M14 10a3 3 0 0 0-2.982 2.627l-1 8A3 3 0 0 0 10 21a1 1 0 0 1-1 1H8a5 5 0 0 1-5-5v-5.185c0-1.442.622-2.813 1.708-3.763l3.999-3.5a5 5 0 0 1 6.586.001l4 3.499c.309.27.559.538.543.984a1 1 0 0 1-.999.964Z");
}

.ghza94bcq {
  d: path("M13 22a1 1 0 0 1-.992-1.124l1-8A1 1 0 0 1 14 12h6a1 1 0 0 1 .992.876l1 8A.997.997 0 0 1 21 22Zm3-8h-1.117l-.25 2H16Zm0 4h-1.617l-.25 2H16Zm2 2h1.867l-.25-2H18Zm1.367-4l-.25-2H18v2Z");
}

</style>
