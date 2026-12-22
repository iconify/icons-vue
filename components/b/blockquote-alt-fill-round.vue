<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="czqt6lbvi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:blockquote-alt-fill-round" /></template>
<style>
.czqt6lbvi {
  fill: currentColor;
  d: path("M2 7a3 3 0 0 1 3-3a1 1 0 0 1 0 2a.997.997 0 0 0-1 1v1a2 2 0 1 1-2 2Zm6 0a3 3 0 0 1 3-3a1 1 0 0 1 0 2a.997.997 0 0 0-1 1v1a2 2 0 1 1-2 2Zm7-1h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2m0 4h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2m6 4a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm0 4a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Z");
}

</style>
