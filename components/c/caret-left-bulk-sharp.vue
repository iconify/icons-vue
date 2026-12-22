<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="v1l_awbbi"/><path class="rit9pwbfe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:caret-left-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.rit9pwbfe {
  d: path("M15 8v8a1.002 1.002 0 0 1-1.707.707l-4-4a1 1 0 0 1 0-1.414l4-4A1 1 0 0 1 15 8m-2 2.414L11.414 12L13 13.586Z");
}

.v1l_awbbi {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M13.293 7.293A1 1 0 0 1 15 8v8a1.002 1.002 0 0 1-1.707.707l-4-4a1 1 0 0 1 0-1.414Z");
}

</style>
