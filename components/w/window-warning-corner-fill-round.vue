<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qi1ug0bli"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-warning-corner-fill-round" /></template>
<style>
.qi1ug0bli {
  fill: currentColor;
  d: path("M2 16V8a5 5 0 0 1 5-5h10a5 5 0 0 1 5 5v3.535a1 1 0 0 1-2 0V9H4v7a3 3 0 0 0 3 3h7a1 1 0 0 1 0 2H7a5 5 0 0 1-5-5m17-1v3a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0m-1 5h.01a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2");
}

</style>
