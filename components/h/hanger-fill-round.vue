<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lxi9z3k5v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hanger-fill-round" /></template>
<style>
.lxi9z3k5v {
  fill: currentColor;
  d: path("m13.154 11.311l6.03 1.868A4.001 4.001 0 0 1 18 21H6a4 4 0 0 1-1.184-7.821l6.261-1.94c.167-.799.602-1.436 1.186-1.987c.191-.182.394-.351.597-.52c.304-.253.627-.508.86-.832c.189-.263.28-.578.28-.9a2 2 0 0 0-4 0a1 1 0 0 1-2 0a4 4 0 0 1 8 0c0 .744-.222 1.464-.657 2.069c-.334.463-.767.836-1.203 1.199c-.352.294-.779.622-.986 1.043");
}

</style>
