<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ec7cwel2z"/><path class="c6o9_rj1w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-upload-corner-bulk" /></template>
<style>
.c6o9_rj1w {
  d: path("M19 17.414V21a1 1 0 0 1-2 0v-3.586l-1.293 1.293a.999.999 0 1 1-1.414-1.414l3-3a1 1 0 0 1 1.414 0l3 3a.999.999 0 1 1-1.414 1.414Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.ec7cwel2z {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M18.018 12h-.03a3 3 0 0 0-2.113.875l-3 3a3.01 3.01 0 0 0-.479 3.626A1 1 0 0 1 11.529 21H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h12a3 3 0 0 1 3 3v5.529a1 1 0 0 1-1.499.867A2.9 2.9 0 0 0 18.018 12");
}

</style>
