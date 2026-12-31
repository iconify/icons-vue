<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="nyw1dcbjd"/><path class="x94342gxq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bring-to-front-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.nyw1dcbjd {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M10 7h4a3 3 0 0 1 3 3v4a3 3 0 0 1-3 3h-4a3 3 0 0 1-3-3v-4a3 3 0 0 1 3-3");
}

.x94342gxq {
  d: path("M4 5v4a1 1 0 0 1 0 2a1.98 1.98 0 0 1-1.414-.586A1.98 1.98 0 0 1 2 9V5c0-.796.316-1.559.879-2.121A3 3 0 0 1 4.999 2H9a2 2 0 0 1 2 2a1 1 0 0 1-2 0H5a.997.997 0 0 0-1 1m3 5a3 3 0 0 1 3-3h4a3 3 0 0 1 3 3v4a3 3 0 0 1-3 3h-4a3 3 0 0 1-3-3Zm2 0v4a.997.997 0 0 0 1 1h4a.997.997 0 0 0 1-1v-4a.997.997 0 0 0-1-1h-4a.997.997 0 0 0-1 1m11 5a1 1 0 0 1 0-2a2 2 0 0 1 2 2v4a3.004 3.004 0 0 1-3 3h-4a2 2 0 0 1-2-2a1 1 0 0 1 2 0h4a1 1 0 0 0 1-1Z");
}

</style>
