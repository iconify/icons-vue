<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f6wjexbmi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-share-corner-fill-sharp" /></template>
<style>
.f6wjexbmi {
  fill: currentColor;
  d: path("M21 11a1 1 0 0 1-1 1h-3a3 3 0 0 0-2.656 4.407a1 1 0 0 1-.176 1.175l-1.293 1.293a2.96 2.96 0 0 0-.785 1.375a1 1 0 0 1-.968.75H4a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h16a1 1 0 0 1 1 1Zm1 8a1 1 0 0 1-2 0v-1.586l-4.293 4.293a.999.999 0 1 1-1.414-1.414L18.586 16H17a1 1 0 0 1 0-2h4a.997.997 0 0 1 1 1Z");
}

</style>
