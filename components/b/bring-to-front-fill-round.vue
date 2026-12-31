<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g5l-s_b_k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bring-to-front-fill-round" /></template>
<style>
.g5l-s_b_k {
  fill: currentColor;
  d: path("M5 4a.997.997 0 0 0-1 1v4a1 1 0 0 1 0 2a2 2 0 0 1-2-2V5a3 3 0 0 1 3-3h4a2 2 0 0 1 2 2a1 1 0 0 1-2 0Zm5 3h4a3 3 0 0 1 3 3v4a3 3 0 0 1-3 3h-4a3 3 0 0 1-3-3v-4a3 3 0 0 1 3-3m12 8v4a3 3 0 0 1-3 3h-4a2 2 0 0 1-2-2a1 1 0 0 1 2 0h4a1 1 0 0 0 1-1v-4a1 1 0 0 1 0-2a2 2 0 0 1 2 2");
}

</style>
