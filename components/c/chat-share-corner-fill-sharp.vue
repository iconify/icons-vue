<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="usl1yweol"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-share-corner-fill-sharp" /></template>
<style>
.usl1yweol {
  fill: currentColor;
  d: path("M22 11a1 1 0 0 1-1 1h-4a3 3 0 0 0-2.656 4.407a1 1 0 0 1-.176 1.175l-.125.125a1 1 0 0 1-.707.293H7.414l-3.707 3.707A1 1 0 0 1 2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1Zm0 8a1 1 0 0 1-2 0v-1.586l-4.293 4.293a.999.999 0 1 1-1.414-1.414L18.586 16H17a1 1 0 0 1 0-2h4a.997.997 0 0 1 1 1Z");
}

</style>
