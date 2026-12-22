<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q1-b_n18k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-vector-fill-round" /></template>
<style>
.q1-b_n18k {
  fill: currentColor;
  d: path("m13.707 2.293l6 6A1 1 0 0 1 20 9v1a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V7a5 5 0 0 1 5-5h4c.265 0 .52.105.707.293M13 4v3a2 2 0 0 0 2 2h3Zm-2 8h2a2 2 0 0 1 2 2h5a1 1 0 0 1 0 2h-1.362a5.7 5.7 0 0 1 1.119 2.149a2 2 0 1 1-2.004.287c-.443-1.275-1.448-2.081-2.755-2.342A2 2 0 0 1 13 18h-2a2 2 0 0 1-1.998-1.906c-1.307.261-2.312 1.067-2.755 2.342a2 2 0 1 1-2.004-.287A5.7 5.7 0 0 1 5.362 16H4a1 1 0 0 1 0-2h5a2 2 0 0 1 2-2m0 4h2v-2h-2Z");
}

</style>
