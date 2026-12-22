<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="awvewac3v"/><path class="bo-_np4xc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:external-link-bulk-sharp" /></template>
<style>
.awvewac3v {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M10 4c.265 0 .52.105.707.293l9 9A1 1 0 0 1 20 14v5a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1Z");
}

.bo-_np4xc {
  d: path("M21 4v5a1 1 0 0 1-2 0V6.414l-5.293 5.293a.999.999 0 1 1-1.414-1.414L17.586 5H15a1 1 0 0 1 0-2h5a.997.997 0 0 1 1 1M6 6v12h12v-4a1 1 0 0 1 2 0v5a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1h5a1 1 0 0 1 0 2Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

</style>
