<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xgw2aun4j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chalkboard-text-fill" /></template>
<style>
.xgw2aun4j {
  fill: currentColor;
  d: path("M5 2h14a3 3 0 0 1 3 3v5.529a1 1 0 0 1-1.499.867a3.01 3.01 0 0 0-3.626.479l-5 5a3 3 0 0 0-.481.626a1 1 0 0 1-.865.499H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3m2 5a1 1 0 0 0 0 2h7a1 1 0 0 0 0-2Zm3 4H7a1 1 0 0 0 0 2h3a1 1 0 0 0 0-2m3.293 7.293l5-5a1 1 0 0 1 1.414 0l2 2a1 1 0 0 1 0 1.414l-5 5a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 0-1.414");
}

</style>
