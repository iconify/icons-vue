<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mtu6vpbqa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:inbox-download-fill" /></template>
<style>
.mtu6vpbqa {
  fill: currentColor;
  d: path("M8.293 8.707a.999.999 0 1 1 1.414-1.414L11 8.586V3a1 1 0 0 1 2 0v5.586l1.293-1.293a.999.999 0 1 1 1.414 1.414l-3 3a1 1 0 0 1-1.414 0Zm9.758-1.391A.999.999 0 0 1 19.2 6.02c.35.072.636.325.749.664l1.999 5.999l.001.001A1 1 0 0 1 22 13v6a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3v-6a1 1 0 0 1 .051-.316l2-6a1.001 1.001 0 0 1 1.898.632L4.387 12H7c1.039 0 1.992.578 2.707 1.293c.313.312.825.707 1.293.707h2c.468 0 .98-.395 1.293-.707C15.008 12.578 15.961 12 17 12h2.613Z");
}

</style>
