<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jwu4h1bjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-minus-corner-fill" /></template>
<style>
.jwu4h1bjd {
  fill: currentColor;
  d: path("M22 6v1H2V6a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3M2 9h20v4a1 1 0 0 1-1 1h-6a2.94 2.94 0 0 0-1.709.531a2.998 2.998 0 0 0-.281 4.72A1 1 0 0 1 12.347 21H5a3 3 0 0 1-3-3Zm13 7h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
