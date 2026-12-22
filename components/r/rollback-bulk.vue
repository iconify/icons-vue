<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yrpn1okqa"/><path class="sn2mqf39v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rollback-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.sn2mqf39v {
  d: path("M17 21a2 2 0 0 1-2-2v-4h-4a2 2 0 0 1-2-2V9H3a1 1 0 0 1 0-2h6a2 2 0 0 1 2 2v4h4a2 2 0 0 1 2 2v4h4a1 1 0 0 1 0 2Z");
}

.yrpn1okqa {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m4.414 8l2.293 2.293a.999.999 0 1 1-1.414 1.414l-3-3a1 1 0 0 1 0-1.414l3-3a.999.999 0 1 1 1.414 1.414Z");
}

</style>
