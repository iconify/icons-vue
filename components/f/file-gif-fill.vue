<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vw9wgi83l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-gif-fill" /></template>
<style>
.vw9wgi83l {
  fill: currentColor;
  d: path("m13.707 2.293l6 6A1 1 0 0 1 20 9v2a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V5a3 3 0 0 1 3-3h6c.265 0 .52.105.707.293M13 4v3a2 2 0 0 0 2 2h3ZM5 17v2c0 .548.452.994 1 1h1v-1a1 1 0 0 1 0-2h1a1 1 0 0 1 1 1v3a1 1 0 0 1-1 1H6a3.01 3.01 0 0 1-3-3v-2a3.01 3.01 0 0 1 3-3h2a1 1 0 0 1 0 2H6a1.01 1.01 0 0 0-1 1m6 4v-6a1 1 0 0 1 2 0v6a1 1 0 0 1-2 0m4-6a1 1 0 0 1 1-1h4a1 1 0 0 1 0 2h-3v1h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0Z");
}

</style>
