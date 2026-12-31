<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zihvi50pa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyboard-off-fill-sharp" /></template>
<style>
.zihvi50pa {
  fill: currentColor;
  d: path("m2.707 2.293l19 19a.999.999 0 1 1-1.414 1.414L17.586 20H3a1 1 0 0 1-1-1V5c0-.164.04-.325.117-.469l-.824-.824a.999.999 0 1 1 1.414-1.414M22 18.757L7.243 4H21a1 1 0 0 1 1 1ZM15 8a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2Zm3.01 0H18a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2m-12 3H6a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2M18 11a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2ZM8 14a1 1 0 0 0 0 2h5.586l-2-2Z");
}

</style>
