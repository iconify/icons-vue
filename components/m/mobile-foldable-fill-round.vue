<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="te1dscc4h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-foldable-fill-round" /></template>
<style>
.te1dscc4h {
  fill: currentColor;
  d: path("M11 2v20h-.72q-.42 0-.824-.115l-4.555-1.302A4 4 0 0 1 2 16.737V7.263a4 4 0 0 1 2.901-3.846l4.555-1.302Q9.86 2 10.28 2Zm2 20V2h.72q.42 0 .824.115l4.555 1.302A4 4 0 0 1 22 7.263v9.474a4 4 0 0 1-2.901 3.846l-4.555 1.302a3 3 0 0 1-.824.115ZM6.01 6H6a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2");
}

</style>
