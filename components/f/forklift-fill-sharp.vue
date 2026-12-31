<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zbpmedbys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:forklift-fill-sharp" /></template>
<style>
.zbpmedbys {
  fill: currentColor;
  d: path("M5 10V4a1 1 0 0 1 1-1h4c.359 0 .69.192.868.504L14.58 10H17V4a1 1 0 0 1 2 0v15h2a1 1 0 0 1 0 2h-3a1 1 0 0 1-1-1v-8h-2v6a3 3 0 0 1-5.829 1H7.829A3.001 3.001 0 0 1 2 18v-7a1 1 0 0 1 1-1Zm7.277 0L9.42 5H7v5Zm-8.049 8.636a1 1 0 1 0 1.544-1.274a1 1 0 0 0-1.544 1.274m7 0a1 1 0 1 0 1.544-1.274a1 1 0 0 0-1.544 1.274");
}

</style>
