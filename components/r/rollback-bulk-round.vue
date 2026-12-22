<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yrpn1okqa"/><path class="n3h65kb-w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rollback-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.n3h65kb-w {
  d: path("M18 21a3 3 0 0 1-3-3v-2a.997.997 0 0 0-1-1h-2a3 3 0 0 1-3-3v-2a.997.997 0 0 0-1-1H3a1 1 0 0 1 0-2h5a3 3 0 0 1 3 3v2a.997.997 0 0 0 1 1h2a3 3 0 0 1 3 3v2a1 1 0 0 0 1 1h3a1 1 0 0 1 0 2Z");
}

.yrpn1okqa {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m4.414 8l2.293 2.293a.999.999 0 1 1-1.414 1.414l-3-3a1 1 0 0 1 0-1.414l3-3a.999.999 0 1 1 1.414 1.414Z");
}

</style>
