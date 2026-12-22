<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pbzd7db0a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-pause-corner-fill-round" /></template>
<style>
.pbzd7db0a {
  fill: currentColor;
  d: path("M20 12h-4a2.99 2.99 0 0 0-3 3v5a1 1 0 0 1-1 1H7a5 5 0 0 1-5-5V6a3 3 0 0 1 3-3h5c.265 0 .52.105.707.293L12.414 5H17a5 5 0 0 1 5 5v1.121a1 1 0 0 1-1.249.969A3 3 0 0 0 20 12m-3 3v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0m4 0v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0");
}

</style>
