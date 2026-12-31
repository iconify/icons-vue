<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tttv39b-n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ruler-triangle-fill" /></template>
<style>
.tttv39b-n {
  fill: currentColor;
  d: path("M2 18h3a1 1 0 0 0 0-2H2v-2h5a1 1 0 0 0 0-2H2v-2h3a1 1 0 0 0 0-2H2V3a1.416 1.416 0 0 1 2.414-1L22 19.586A1.416 1.416 0 0 1 21 22H5a3 3 0 0 1-3-3Z");
}

</style>
