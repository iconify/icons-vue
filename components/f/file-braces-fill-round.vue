<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hjttbcctd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-braces-fill-round" /></template>
<style>
.hjttbcctd {
  fill: currentColor;
  d: path("M19.707 8.293A1 1 0 0 1 20 9v8a5 5 0 0 1-1.464 3.536A5 5 0 0 1 15 22H9a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5h4c.265 0 .52.105.707.293ZM13 7a2 2 0 0 0 2 2h3l-5-5Zm-3 6a1 1 0 0 0 0-2a2 2 0 0 0-2 2v.586l-.207.207a1.706 1.706 0 0 0 0 2.414l.207.207V17a2 2 0 0 0 2 2a1 1 0 0 0 0-2v-.586A2 2 0 0 0 9.414 15A2 2 0 0 0 10 13.586Zm4 0v.586A2 2 0 0 0 14.586 15A2 2 0 0 0 14 16.414V17a1 1 0 0 0 0 2a2 2 0 0 0 2-2v-.586l.207-.207a1.706 1.706 0 0 0 0-2.414L16 13.586V13a2 2 0 0 0-2-2a1 1 0 0 0 0 2");
}

</style>
