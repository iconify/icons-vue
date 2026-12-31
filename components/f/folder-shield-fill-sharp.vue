<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w-sswnb-d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-shield-fill-sharp" /></template>
<style>
.w-sswnb-d {
  fill: currentColor;
  d: path("M10 3c.265 0 .52.105.707.293L12.414 5H21a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1Zm-2 8v1c0 1.087.283 2.142.969 3c.676.844 1.629 1.417 2.584 1.894a1 1 0 0 0 .894 0C14.546 15.845 15.999 14.581 16 12v-1a1 1 0 0 0-1-1c-.883 0-1.72-.349-2.445-.832a1 1 0 0 0-1.11 0C10.72 9.651 9.883 10 9 10a1 1 0 0 0-1 1");
}

</style>
