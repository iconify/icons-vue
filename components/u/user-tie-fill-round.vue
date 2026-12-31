<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j507aob1x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-tie-fill-round" /></template>
<style>
.j507aob1x {
  fill: currentColor;
  d: path("M7.393 5.053a5.001 5.001 0 1 1 9.213 3.896a5.001 5.001 0 0 1-9.213-3.896m3.073 9.115l.416.832l-.776 1.553a1 1 0 0 0 0 .894l1 2a.998.998 0 0 0 1.788 0l1-2a1 1 0 0 0 0-.894L13.118 15l.416-.832A7.01 7.01 0 0 1 19 21a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1a6.9 6.9 0 0 1 .551-2.725a7 7 0 0 1 4.915-4.107");
}

</style>
