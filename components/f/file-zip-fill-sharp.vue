<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lbhgpwb1i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-zip-fill-sharp" /></template>
<style>
.lbhgpwb1i {
  fill: currentColor;
  d: path("M5 2h8c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v2a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1m8 2v5h5ZM8 14a1 1 0 0 1 .832 1.555L5.869 20H8a1 1 0 0 1 0 2H4a1 1 0 0 1-.832-1.555L6.131 16H4a1 1 0 0 1 0-2Zm5 7a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0Zm2-6a1 1 0 0 1 1-1h2a3 3 0 1 1 0 6h-1v1a1 1 0 0 1-2 0Zm2 1v2h1a1 1 0 0 0 0-2Z");
}

</style>
