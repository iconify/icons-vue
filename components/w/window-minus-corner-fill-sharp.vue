<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dtk_a3bof"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-minus-corner-fill-sharp" /></template>
<style>
.dtk_a3bof {
  fill: currentColor;
  d: path("M22 4v3H2V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1M2 9h20v4a1 1 0 0 1-1 1h-6a2.94 2.94 0 0 0-1.709.531a2.998 2.998 0 0 0-.281 4.72A1 1 0 0 1 12.347 21H3a1 1 0 0 1-1-1Zm13 7h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
