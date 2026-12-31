<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jo273863x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:steering-wheel-fill-sharp" /></template>
<style>
.jo273863x {
  fill: currentColor;
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12m8.05-2.28a3 3 0 0 1 3.9 0l4.425-2.556a8.003 8.003 0 0 0-12.75 0Zm-1 1.731L4.624 8.896a8.004 8.004 0 0 0 6.372 11.043H11v-5.11a3 3 0 0 1-1.95-3.378m10.326-2.555l-4.426 2.555A3 3 0 0 1 13 14.829v5.11a8.003 8.003 0 0 0 6.376-11.043");
}

</style>
