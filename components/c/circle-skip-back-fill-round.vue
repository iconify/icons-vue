<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wlz4ovbna"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-skip-back-fill-round" /></template>
<style>
.wlz4ovbna {
  fill: currentColor;
  d: path("M2.786 8.107C4.936 3.02 10.804.639 15.892 2.788s7.469 8.016 5.32 13.104s-8.016 7.469-13.104 5.32S.637 13.195 2.786 8.107m9.634 1.006l-1 1.5a2.5 2.5 0 0 0 0 2.774l1 1.5A2.5 2.5 0 0 0 17 13.5v-3a2.5 2.5 0 0 0-4.58-1.387M9 15V9a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0");
}

</style>
