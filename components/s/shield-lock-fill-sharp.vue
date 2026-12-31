<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rm05_1l7f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shield-lock-fill-sharp" /></template>
<style>
.rm05_1l7f {
  fill: currentColor;
  d: path("M21 6v4c-.001 5.712-3.495 9.647-8.594 11.914a1 1 0 0 1-.812 0C6.495 19.647 3.001 15.712 3 10V6a1 1 0 0 1 1-1c2.738-.001 5.246-1.185 7.4-2.8a1 1 0 0 1 1.2 0C14.754 3.815 17.262 4.999 20 5a1 1 0 0 1 1 1m-6 4a3 3 0 1 0-6 0a1 1 0 0 0-1 1v4a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1v-4a1 1 0 0 0-1-1m-2 0h-2a1 1 0 0 1 2 0");
}

</style>
