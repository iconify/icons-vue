<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s6yflfbun"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clipboard-search-fill-round" /></template>
<style>
.s6yflfbun {
  fill: currentColor;
  d: path("M13 2c1.298 0 2.451.838 2.854 2.072A5.01 5.01 0 0 1 20 9v8a5 5 0 0 1-1.464 3.536A5 5 0 0 1 15 22H9a5 5 0 0 1-5-5V9a5.006 5.006 0 0 1 4.146-4.928A3.005 3.005 0 0 1 11 2Zm0 2h-2a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2m.165 12.579l1.128 1.128a.999.999 0 1 0 1.414-1.414l-1.128-1.128a3.5 3.5 0 1 0-1.414 1.414");
}

</style>
