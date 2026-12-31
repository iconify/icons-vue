<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v2bc4gb1i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bring-to-front-fill" /></template>
<style>
.v2bc4gb1i {
  fill: currentColor;
  d: path("M4 9a1 1 0 0 1 0 2a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h5a2 2 0 0 1 2 2a1 1 0 0 1-2 0H4Zm5-2h6a2 2 0 0 1 2 2v6a2 2 0 0 1-2 2H9a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2m13 8v5a2 2 0 0 1-2 2h-5a2 2 0 0 1-2-2a1 1 0 0 1 2 0h5v-5a1 1 0 0 1 0-2a2 2 0 0 1 2 2");
}

</style>
