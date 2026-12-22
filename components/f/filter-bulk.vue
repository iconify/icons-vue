<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="nbpc6jsby"/><path class="nen-bgrlv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:filter-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.nbpc6jsby {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5 3h14a2 2 0 0 1 2 2v.586A2 2 0 0 1 20.414 7L15 12.414v4.968a2 2 0 0 1-1.106 1.789l-2.552 1.276A1.618 1.618 0 0 1 9 19v-6.586L3.586 7A2 2 0 0 1 3 5.586V5a2 2 0 0 1 2-2");
}

.nen-bgrlv {
  d: path("M19 3a2 2 0 0 1 2 2v.586A2 2 0 0 1 20.414 7L15 12.414v4.968a2 2 0 0 1-1.106 1.789l-2.552 1.276A1.618 1.618 0 0 1 9 19v-6.586L3.586 7A2 2 0 0 1 3 5.586V5a2 2 0 0 1 2-2ZM5 5v.586L10.414 11A2 2 0 0 1 11 12.414v5.968l2-1v-4.968A2 2 0 0 1 13.586 11L19 5.586V5Z");
}

</style>
