<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bz3rp2bvq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bug-off-fill-sharp" /></template>
<style>
.bz3rp2bvq {
  fill: currentColor;
  d: path("m3.707 1.293l19 19a.999.999 0 1 1-1.414 1.414l-4.767-4.767A5.98 5.98 0 0 1 13 18.918v-5.504l-2-2v7.504a6 6 0 0 1-3.031-1.473l-2.262 2.262a.999.999 0 1 1-1.414-1.414l2.431-2.432A6 6 0 0 1 6.082 14H3a1 1 0 0 1 0-2h3v-.586L3.293 8.707a.999.999 0 1 1 1.414-1.414L6 8.586V8h1.586L2.293 2.707a.999.999 0 1 1 1.414-1.414m6.296 3.468l-.708-.708A4 4 0 0 1 15.874 6h-4.631ZM18 8.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L18 11.414v1.343L13.243 8H18Z");
}

</style>
