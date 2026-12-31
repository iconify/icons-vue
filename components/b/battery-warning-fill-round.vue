<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_k9y2bgc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:battery-warning-fill-round" /></template>
<style>
.j_k9y2bgc {
  fill: currentColor;
  d: path("M6 6h9a4 4 0 0 1 4 4v4a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4v-4a4 4 0 0 1 4-4m4 2v5a1 1 0 0 0 2 0V8a1 1 0 0 0-2 0m12 6a1 1 0 0 1-2 0v-4a1 1 0 0 1 2 0Zm-11 3h.01a1 1 0 0 0 0-2H11a1 1 0 0 0 0 2");
}

</style>
