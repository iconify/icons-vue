<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wzx5_8bwv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tag-off-fill-sharp" /></template>
<style>
.wzx5_8bwv {
  fill: currentColor;
  d: path("m8 17.414l-5.293 5.293a.999.999 0 1 1-1.414-1.414L6.586 16l-3.293-3.293A1 1 0 0 1 3 12V4a1 1 0 0 1 1-1h8c.265 0 .52.105.707.293L16 6.586l5.293-5.293a.999.999 0 1 1 1.414 1.414ZM7 9a2 2 0 1 0 3.999.001A2 2 0 0 0 7 9m10.414 1.828l1.414-1.414l1.879 1.879a1 1 0 0 1 0 1.414l-8 8a1 1 0 0 1-1.414 0l-1.879-1.879Z");
}

</style>
