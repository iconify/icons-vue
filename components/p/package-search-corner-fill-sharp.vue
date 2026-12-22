<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f8menybql"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-search-corner-fill-sharp" /></template>
<style>
.f8menybql {
  fill: currentColor;
  d: path("M6 3h12c.379 0 .725.214.894.553l2 3.999v.001c.07.139.106.292.106.447v3.245a1 1 0 0 1-2 0V9H5v10h6.245a1 1 0 0 1 0 2H4a1 1 0 0 1-1-1V8c0-.155.036-.308.106-.447l2-4A1 1 0 0 1 6 3m15.321 16.907l1.386 1.386a.999.999 0 1 1-1.414 1.414l-1.386-1.386a3.83 3.83 0 1 1 1.414-1.414m-2.028-.614a1.829 1.829 0 1 0-2.587-2.586a1.829 1.829 0 0 0 2.587 2.586");
}

</style>
