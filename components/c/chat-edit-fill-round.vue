<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xbb_fjbzl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-edit-fill-round" /></template>
<style>
.xbb_fjbzl {
  fill: currentColor;
  d: path("M17 18H9c-.749 0-1.737.152-2.293.707l-1 1a1.71 1.71 0 0 1-1.498.485c-.461-.078-.866-.328-1.193-.655a3.4 3.4 0 0 1-.732-1.116A3.7 3.7 0 0 1 2 17V7a5 5 0 0 1 5-5h10a5 5 0 0 1 5 5v6a5 5 0 0 1-5 5m-9-7v2a1 1 0 0 0 1 1h2c.265 0 .52-.105.707-.293L15 10.414a2 2 0 0 0 0-2.828L14.414 7a2 2 0 0 0-2.828 0l-3.293 3.293A1 1 0 0 0 8 11");
}

</style>
