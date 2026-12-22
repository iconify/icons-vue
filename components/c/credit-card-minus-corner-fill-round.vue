<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ixmkcmb-e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-minus-corner-fill-round" /></template>
<style>
.ixmkcmb-e {
  fill: currentColor;
  d: path("M21.901 8H2.099A5.01 5.01 0 0 1 7 4h10a5.01 5.01 0 0 1 4.901 4M2 10h20v3a1 1 0 0 1-1 1h-6a2.996 2.996 0 0 0-3.005 2.999a2.96 2.96 0 0 0 .401 1.502A1 1 0 0 1 11.529 20H7a5 5 0 0 1-5-5Zm5 4a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2Zm8 2h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
