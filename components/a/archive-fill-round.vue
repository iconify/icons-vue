<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hjx-u9w-t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:archive-fill-round" /></template>
<style>
.hjx-u9w-t {
  fill: currentColor;
  d: path("M5 3h14a3 3 0 0 1 0 6H5a3 3 0 0 1 0-6m15 8v5a5 5 0 0 1-1.464 3.536A5 5 0 0 1 15 21H9a5 5 0 0 1-5-5v-5Zm-6 2h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
