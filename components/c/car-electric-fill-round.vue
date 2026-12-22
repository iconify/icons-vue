<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xc242433g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:car-electric-fill-round" /></template>
<style>
.xc242433g {
  fill: currentColor;
  d: path("M9 20a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1v-1.171A3 3 0 0 1 3 16v-5.056a4.94 4.94 0 0 1 .528-2.236L5 5.764A5 5 0 0 1 9.472 3h5.056A5 5 0 0 1 19 5.764l1.472 2.944c.35.694.53 1.46.528 2.236V16c0 1.27-.803 2.405-2 2.829V20a1 1 0 0 1-1 1h-2a1 1 0 0 1-1-1v-1H9Zm3.414-10l1.293-1.293a.999.999 0 1 0-1.414-1.414l-3 3A1 1 0 0 0 10 12h1.586l-1.293 1.293a.999.999 0 1 0 1.414 1.414l3-3A1 1 0 0 0 14 10Z");
}

</style>
