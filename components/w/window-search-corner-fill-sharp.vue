<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kqi2oivfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-search-corner-fill-sharp" /></template>
<style>
.kqi2oivfg {
  fill: currentColor;
  d: path("M22 4v3H2V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1M2 9h20v2.859a1 1 0 0 1-1.439.899a5.832 5.832 0 0 0-8.396 5.264a5.8 5.8 0 0 0 .256 1.685A1 1 0 0 1 11.465 21H3a1 1 0 0 1-1-1Zm19.321 10.907l1.386 1.386a.999.999 0 1 1-1.414 1.414l-1.386-1.386a3.83 3.83 0 1 1 1.414-1.414m-2.028-.614a1.829 1.829 0 1 0-2.587-2.586a1.829 1.829 0 0 0 2.587 2.586");
}

</style>
