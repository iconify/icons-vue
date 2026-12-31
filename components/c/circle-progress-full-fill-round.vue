<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cvcs2uygr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-progress-full-fill-round" /></template>
<style>
.cvcs2uygr {
  fill: currentColor;
  d: path("M2.786 8.107C4.936 3.02 10.804.639 15.892 2.788s7.469 8.016 5.32 13.104s-8.016 7.469-13.104 5.32S.637 13.195 2.786 8.107m1.842 7.007A8.003 8.003 0 0 0 19.37 8.887a8.001 8.001 0 0 0-14.742 6.227M6 12a6 6 0 1 1 12 0a6 6 0 0 1-12 0");
}

</style>
