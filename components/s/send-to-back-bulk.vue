<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jmyp2lbhr"/><path class="veohx4btq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:send-to-back-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.jmyp2lbhr {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 4a2 2 0 0 1 2-2h5a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2Zm11 11a2 2 0 0 1 2-2h5a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-5a2 2 0 0 1-2-2Z");
}

.veohx4btq {
  d: path("M14 7h1a2 2 0 0 1 2 2v1a1 1 0 0 1-2 0V9h-1a1 1 0 0 1 0-2m-7 8v-1a1 1 0 0 1 2 0v1h1a1 1 0 0 1 0 2H9a2 2 0 0 1-2-2");
}

</style>
