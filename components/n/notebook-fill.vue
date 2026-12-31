<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h2kk7gbyp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:notebook-fill" /></template>
<style>
.h2kk7gbyp {
  fill: currentColor;
  d: path("M7 3v18H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3Zm2 18V3h9a3 3 0 0 1 3 3v12a3 3 0 0 1-3 3Zm3-14a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2Zm4 4h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
