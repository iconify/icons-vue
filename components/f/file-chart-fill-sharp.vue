<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n61h8ns4p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-chart-fill-sharp" /></template>
<style>
.n61h8ns4p {
  fill: currentColor;
  d: path("M13 2c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v12a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1Zm0 7h5l-5-5Zm0 9v-6a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0m3 0v-4a1 1 0 0 0-2 0v4a1 1 0 0 0 2 0m-6 0v-2a1 1 0 0 0-2 0v2a1 1 0 0 0 2 0");
}

</style>
