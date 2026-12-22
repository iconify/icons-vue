<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="txf_xpbow"/><path class="fkaciwbhb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-search-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.fkaciwbhb {
  d: path("M19.907 21.321a3.83 3.83 0 1 1 1.414-1.414l1.386 1.386a.999.999 0 1 1-1.414 1.414Zm-.614-2.028a1.829 1.829 0 1 0-2.587-2.586a1.829 1.829 0 0 0 2.587 2.586");
}

.txf_xpbow {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M11.859 22H8a5 5 0 0 1-5-5v-5.185c0-1.442.622-2.813 1.708-3.763l3.999-3.5a5 5 0 0 1 6.586.001l4 3.499c.48.42.876.928 1.164 1.497c.29.568.468 1.187.523 1.823a1 1 0 0 1-1.287 1.045a5.835 5.835 0 0 0-6.936 8.144a.998.998 0 0 1-.898 1.439");
}

</style>
