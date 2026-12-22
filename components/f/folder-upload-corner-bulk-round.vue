<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="s30m55cwp"/><path class="c6o9_rj1w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-upload-corner-bulk-round" /></template>
<style>
.c6o9_rj1w {
  d: path("M19 17.414V21a1 1 0 0 1-2 0v-3.586l-1.293 1.293a.999.999 0 1 1-1.414-1.414l3-3a1 1 0 0 1 1.414 0l3 3a.999.999 0 1 1-1.414 1.414Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.s30m55cwp {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M10.707 3.293L12.414 5H17a5 5 0 0 1 5 5v2.336a1.002 1.002 0 0 1-1.707.707l-.168-.168A2.97 2.97 0 0 0 18.018 12h-.03a3 3 0 0 0-2.113.875l-3 3a3.01 3.01 0 0 0-.479 3.626A1 1 0 0 1 11.529 21H7a5 5 0 0 1-5-5V6a3 3 0 0 1 3-3h5c.265 0 .52.105.707.293");
}

</style>
