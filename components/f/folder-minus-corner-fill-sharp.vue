<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gle_gz8xd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-minus-corner-fill-sharp" /></template>
<style>
.gle_gz8xd {
  fill: currentColor;
  d: path("M22 13a1 1 0 0 1-1 1h-6a2.94 2.94 0 0 0-1.709.531a2.998 2.998 0 0 0-.281 4.72A1 1 0 0 1 12.347 21H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h7c.265 0 .52.105.707.293L12.414 5H21a1 1 0 0 1 1 1Zm-7 3h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
