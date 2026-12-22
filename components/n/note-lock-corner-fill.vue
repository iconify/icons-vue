<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q99uq8ane"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-lock-corner-fill" /></template>
<style>
.q99uq8ane {
  fill: currentColor;
  d: path("M12 18v2a1 1 0 0 1-1 1H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h12a3 3 0 0 1 3 3v4.337a1 1 0 0 1-1.333.943a5 5 0 0 0-6.582 3.768c-.031.16-.101.31-.203.437A4 4 0 0 0 12 18m10 0v2a2 2 0 0 1-2 2h-4a2 2 0 0 1-2-2v-2c0-.715.38-1.376 1-1.733V16a3 3 0 1 1 6 0v.267A2 2 0 0 1 22 18m-5-2h2a1 1 0 0 0-2 0m-1 4h4v-2h-4Z");
}

</style>
