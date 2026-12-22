<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="owqfhpbwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-plus-corner-fill-round" /></template>
<style>
.owqfhpbwu {
  fill: currentColor;
  d: path("M21.901 8H2.099A5.01 5.01 0 0 1 7 4h10a5.01 5.01 0 0 1 4.901 4M2 10h20v2.347a1 1 0 0 1-1.747.665a2.996 2.996 0 0 0-4.4-.114a2.95 2.95 0 0 0-.781 1.425a1 1 0 0 1-.749.749a3.007 3.007 0 0 0-2.233 3.678a1 1 0 0 1-.968 1.25H7a5 5 0 0 1-5-5Zm5 4a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2Zm12 7a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0v2h2a1 1 0 0 1 0 2h-2Z");
}

</style>
