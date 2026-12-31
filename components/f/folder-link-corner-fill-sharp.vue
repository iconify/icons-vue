<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wqtp53bnt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-link-corner-fill-sharp" /></template>
<style>
.wqtp53bnt {
  fill: currentColor;
  d: path("M8.285 21H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h7c.265 0 .52.105.707.293L12.414 5H21a1 1 0 0 1 1 1v5.669a1 1 0 0 1-1.429.903A5.9 5.9 0 0 0 18 12a3 3 0 0 0-1.125.214a1 1 0 0 1-.75 0A3 3 0 0 0 15 12a5.9 5.9 0 0 0-2.288.447c-.716.29-1.367.72-1.913 1.266c-1.589 1.528-2.185 3.894-1.556 6.001A1 1 0 0 1 8.285 21M15 22a4 4 0 0 1 0-8a1 1 0 0 1 0 2a2 2 0 1 0 0 4a1 1 0 0 1 0 2m3-8a4 4 0 0 1 0 8a1 1 0 0 1 0-2a2 2 0 1 0 0-4a1 1 0 0 1 0-2m-3 3h3a1 1 0 0 1 0 2h-3a1 1 0 0 1 0-2");
}

</style>
