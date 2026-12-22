<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mj4j5h71q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:grill-fill-sharp" /></template>
<style>
.mj4j5h71q {
  fill: currentColor;
  d: path("M7 3a1 1 0 0 1 2 0v2a1 1 0 0 1-2 0Zm4 0a1 1 0 0 1 2 0v2a1 1 0 0 1-2 0Zm4 0a1 1 0 0 1 2 0v2a1 1 0 0 1-2 0ZM3 8h18a1 1 0 0 1 0 2h-.16a9.08 9.08 0 0 1-3.644 5.426l1.753 5.258a1.001 1.001 0 0 1-1.898.632l-1.64-4.92a9.07 9.07 0 0 1-6.822 0l-1.64 4.92a1.001 1.001 0 0 1-1.898-.632l1.753-5.258A9.08 9.08 0 0 1 3.16 10H3a1 1 0 0 1 0-2");
}

</style>
