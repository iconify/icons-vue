<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lrn3t7bdt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-pause-corner-fill" /></template>
<style>
.lrn3t7bdt {
  fill: currentColor;
  d: path("M19 12h-3a2.99 2.99 0 0 0-3 3v6a1 1 0 0 1-1 1H7a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v2a1 1 0 0 1-1 1m-6-8v2a2 2 0 0 0 2 2h2Zm4 11v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0m4 0v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0");
}

</style>
