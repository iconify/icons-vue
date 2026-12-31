<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ocpo15irn"/><path class="lfvgp9kmx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:american-football-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.lfvgp9kmx {
  d: path("m14.707 2.293l7 7a.999.999 0 1 1-1.414 1.414l-7-7a.999.999 0 1 1 1.414-1.414m-6.414 12l.793-.793l-.793-.793a.999.999 0 1 1 1.414-1.414l.793.793l1.586-1.586l-.793-.793a.999.999 0 1 1 1.414-1.414l.793.793l.793-.793a.999.999 0 1 1 1.414 1.414l-.793.793l.793.793a.999.999 0 1 1-1.414 1.414l-.793-.793l-1.586 1.586l.793.793a.999.999 0 1 1-1.414 1.414l-.793-.793l-.793.793a.999.999 0 1 1-1.414-1.414m-4.586-1l7 7a.999.999 0 1 1-1.414 1.414l-7-7a.999.999 0 1 1 1.414-1.414");
}

.ocpo15irn {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M21 2a1 1 0 0 1 1 1v7c0 6.627-5.373 12-12 12H3a1 1 0 0 1-1-1v-7C2 7.373 7.373 2 14 2Z");
}

</style>
