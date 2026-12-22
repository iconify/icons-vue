<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g57lzccjg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:courthouse-fill-round" /></template>
<style>
.g57lzccjg {
  fill: currentColor;
  d: path("M19 8h-1v8a2 2 0 0 1 2 2v2h1a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2h1v-2a2 2 0 0 1 2-2V8H5a1.424 1.424 0 0 1-.579-2.726l5.548-2.466a5 5 0 0 1 4.062 0l5.548 2.466A1.424 1.424 0 0 1 19 8m-8 0H8v8h3Zm2 0v8h3V8Z");
}

</style>
