<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pv_oakugp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mistral-fill-round" /></template>
<style>
.pv_oakugp {
  fill: currentColor;
  d: path("M5.9 5h1a1 1 0 0 1 0 2h-1a1 1 0 0 1 0-2m11.2 0h1a1 1 0 0 1 0 2h-1a1 1 0 0 1 0-2M5.9 8h3.8a1 1 0 0 1 0 2H5.9a1 1 0 0 1 0-2m8.4 0h3.8a1 1 0 0 1 0 2h-3.8a1 1 0 0 1 0-2m-8.4 3h12.2a1 1 0 0 1 0 2H5.9a1 1 0 0 1 0-2m0 3h1a1 1 0 0 1 0 2h-1a1 1 0 0 1 0-2m5.6 0h1a1 1 0 0 1 0 2h-1a1 1 0 0 1 0-2m5.6 0h1a1 1 0 0 1 0 2h-1a1 1 0 0 1 0-2m-14 3h6.6a1 1 0 0 1 0 2H3.1a1 1 0 0 1 0-2m11.2 0h6.6a1 1 0 0 1 0 2h-6.6a1 1 0 0 1 0-2");
}

</style>
