<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yktgjtkez"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:skateboard-fill-sharp" /></template>
<style>
.yktgjtkez {
  fill: currentColor;
  d: path("M3.555 8.168L6.303 10h11.394l2.748-1.832a1 1 0 0 1 1.11 1.664l-3 2a1 1 0 0 1-.34.145a3 3 0 1 1-4.451.023h-3.528a3 3 0 1 1-4.451-.023a1 1 0 0 1-.34-.145l-3-2a1 1 0 0 1 1.11-1.664M7 14a1 1 0 1 0 2 0a1 1 0 0 0-2 0m8 0a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
