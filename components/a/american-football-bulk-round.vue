<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sznw9obma"/><path class="lfvgp9kmx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:american-football-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.lfvgp9kmx {
  d: path("m14.707 2.293l7 7a.999.999 0 1 1-1.414 1.414l-7-7a.999.999 0 1 1 1.414-1.414m-6.414 12l.793-.793l-.793-.793a.999.999 0 1 1 1.414-1.414l.793.793l1.586-1.586l-.793-.793a.999.999 0 1 1 1.414-1.414l.793.793l.793-.793a.999.999 0 1 1 1.414 1.414l-.793.793l.793.793a.999.999 0 1 1-1.414 1.414l-.793-.793l-1.586 1.586l.793.793a.999.999 0 1 1-1.414 1.414l-.793-.793l-.793.793a.999.999 0 1 1-1.414-1.414m-4.586-1l7 7a.999.999 0 1 1-1.414 1.414l-7-7a.999.999 0 1 1 1.414-1.414");
}

.sznw9obma {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M18 2a4 4 0 0 1 4 4v4c0 6.627-5.373 12-12 12H6a4 4 0 0 1-4-4v-4C2 7.373 7.373 2 14 2Z");
}

</style>
