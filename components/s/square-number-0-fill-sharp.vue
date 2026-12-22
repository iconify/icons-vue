<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m-gj_cwrg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-number-0-fill-sharp" /></template>
<style>
.m-gj_cwrg {
  fill: currentColor;
  d: path("M2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1m13-6V9a3 3 0 1 0-6 0v6a3 3 0 1 0 6 0m-2-6v6a1 1 0 0 1-2 0V9a1 1 0 0 1 2 0");
}

</style>
