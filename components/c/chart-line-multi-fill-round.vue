<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ur0z7nb1k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-line-multi-fill-round" /></template>
<style>
.ur0z7nb1k {
  fill: currentColor;
  d: path("M8.525 7.061A3.88 3.88 0 0 1 13.6 6.7a1.88 1.88 0 0 0 2.461-.175l4.232-4.232a.999.999 0 1 1 1.414 1.414l-4.232 4.232A3.88 3.88 0 0 1 12.4 8.3a1.88 1.88 0 0 0-2.461.175l-2.232 2.232a.999.999 0 1 1-1.414-1.414ZM4 16a3 3 0 0 0 3 3h14a1 1 0 0 1 0 2H7a5 5 0 0 1-5-5V4a1 1 0 0 1 2 0Zm2.4-.8l2.211-1.658a4.62 4.62 0 0 1 4.836-.436a2.42 2.42 0 0 0 2.631-.306l4.282-3.568a1 1 0 1 1 1.28 1.536l-4.282 3.569a4.42 4.42 0 0 1-4.805.557a2.62 2.62 0 0 0-2.742.248L7.6 16.8a1 1 0 0 1-1.2-1.6");
}

</style>
