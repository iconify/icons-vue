<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nv4rgdc8p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-lock-corner-fill-round" /></template>
<style>
.nv4rgdc8p {
  fill: currentColor;
  d: path("M2 16V8a5 5 0 0 1 5-5h10a5 5 0 0 1 5 5v2.343a1 1 0 0 1-2 0V9H4v7a3 3 0 0 0 3 3h4a1 1 0 0 1 0 2H7a5 5 0 0 1-5-5m17 6h-2a3 3 0 0 1-2-5.236V16a3 3 0 1 1 6 0v.764A3 3 0 0 1 19 22m0-6a1 1 0 0 0-2 0Zm-2 4h2a1 1 0 0 0 0-2h-2a1 1 0 0 0 0 2");
}

</style>
