<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d6t5bcbbn"/><path class="nw-kzcccn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-warning-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.d6t5bcbbn {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M10.707 3.293L12.414 5H17a5 5 0 0 1 5 5v2.347a1 1 0 0 1-1.749.662A3.002 3.002 0 0 0 15 15v5a1 1 0 0 1-1 1H7a5 5 0 0 1-5-5V6a3 3 0 0 1 3-3h5c.265 0 .52.105.707.293");
}

.nw-kzcccn {
  d: path("M19 18a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Zm-.99 2a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Z");
}

</style>
