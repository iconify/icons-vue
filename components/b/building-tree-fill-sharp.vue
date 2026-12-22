<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p4b6mgbfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-tree-fill-sharp" /></template>
<style>
.p4b6mgbfm {
  fill: currentColor;
  d: path("M21 21H9v-5a1 1 0 0 0-2 0v5H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h10a1 1 0 0 1 1 1v15h4v-2.171A3 3 0 0 1 16 14v-3a3 3 0 1 1 6 0v3c0 1.27-.803 2.405-2 2.829V19h1a1 1 0 0 1 0 2M9 7H7a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2m0 4H7a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2");
}

</style>
