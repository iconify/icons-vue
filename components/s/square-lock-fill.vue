<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wymykzbym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-lock-fill" /></template>
<style>
.wymykzbym {
  fill: currentColor;
  d: path("M5 2h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3m10 9.267V10a3 3 0 1 0-6 0v1.267A2 2 0 0 0 8 13v2a2 2 0 0 0 2 2h4a2 2 0 0 0 2-2v-2c0-.715-.38-1.376-1-1.733M13 11h-2v-1a1 1 0 0 1 2 0Z");
}

</style>
