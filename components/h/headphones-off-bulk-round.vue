<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jn3x_bcnn"/><path class="ifesw-bzf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:headphones-off-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ifesw-bzf {
  d: path("M2.293 21.293L16.032 7.554A6 6 0 0 0 6 12a1 1 0 0 1-2 0a8.003 8.003 0 0 1 13.447-5.862l3.846-3.845a.999.999 0 1 1 1.414 1.414l-19 19a.999.999 0 1 1-1.414-1.414");
}

.jn3x_bcnn {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m9 16l-4 4a3 3 0 0 1-3-3v-3a3 3 0 0 1 3-3h1a3 3 0 0 1 3 3Zm6-1.757L18.243 11H19a3 3 0 0 1 3 3v3a3 3 0 0 1-3 3h-1a3 3 0 0 1-3-3Z");
}

</style>
