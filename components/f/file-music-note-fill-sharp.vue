<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m5lw_pbha"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-music-note-fill-sharp" /></template>
<style>
.m5lw_pbha {
  fill: currentColor;
  d: path("M13 2c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v12a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1Zm0 7h5l-5-5Zm0 8v-3.613l1.684.562a1.001 1.001 0 0 0 .632-1.898l-3-1A1.002 1.002 0 0 0 11 12v3a2 2 0 1 0 2 2");
}

</style>
