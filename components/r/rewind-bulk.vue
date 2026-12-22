<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sof1l1pss"/><path class="s6g9uopwr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rewind-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.s6g9uopwr {
  d: path("M9.24 6.341A2.5 2.5 0 0 1 13 8.5v.897l5.24-3.056A2.5 2.5 0 0 1 22 8.5v7a2.501 2.501 0 0 1-3.76 2.159L13 14.603v.897a2.501 2.501 0 0 1-3.76 2.159l-6-3.5a2.5 2.5 0 0 1 0-4.318Zm1.008 1.727l-6 3.5a.5.5 0 0 0 0 .864l6 3.5A.501.501 0 0 0 11 15.5v-7a.501.501 0 0 0-.752-.432m9 0l-6 3.5a.5.5 0 0 0 0 .864l6 3.5A.501.501 0 0 0 20 15.5v-7a.501.501 0 0 0-.752-.432");
}

.sof1l1pss {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9.24 6.341A2.5 2.5 0 0 1 13 8.5v.897l5.24-3.056A2.5 2.5 0 0 1 22 8.5v7a2.501 2.501 0 0 1-3.76 2.159L13 14.603v.897a2.501 2.501 0 0 1-3.76 2.159l-6-3.5a2.5 2.5 0 0 1 0-4.318Z");
}

</style>
