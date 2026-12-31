<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="op3j_4bvg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clipboard-search-corner-fill" /></template>
<style>
.op3j_4bvg {
  fill: currentColor;
  d: path("M10 2h4a2 2 0 0 1 2 2h1a3 3 0 0 1 3 3v4.239a1 1 0 0 1-1.146.989a5.834 5.834 0 0 0-6.666 5.257a5.74 5.74 0 0 0 .569 3.076a.998.998 0 0 1-.898 1.439H7a3 3 0 0 1-3-3V7a3 3 0 0 1 3-3h1a2 2 0 0 1 2-2m4 2h-4v2h4Zm7.321 15.907l1.386 1.386a.999.999 0 1 1-1.414 1.414l-1.386-1.386a3.83 3.83 0 1 1 1.414-1.414m-2.028-.614a1.829 1.829 0 1 0-2.587-2.586a1.829 1.829 0 0 0 2.587 2.586");
}

</style>
