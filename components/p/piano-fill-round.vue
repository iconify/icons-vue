<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zipl-ospc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:piano-fill-round" /></template>
<style>
.zipl-ospc {
  fill: currentColor;
  d: path("M22 13H2V9a7 7 0 0 1 7-7c1.379 0 2.61.474 3.621 1.414c.828.771 1.424 1.746 2.005 2.706c.244.402.488.806.755 1.192c.228.328.474.647.762.924C16.672 8.742 17.264 9 18 9a3.994 3.994 0 0 1 4 4M7 15v2a1 1 0 0 0 2 0v-2h2v2a1 1 0 0 0 2 0v-2h2v2a1 1 0 0 0 2 0v-2h5v2a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22H7a5 5 0 0 1-5-5v-2Z");
}

</style>
