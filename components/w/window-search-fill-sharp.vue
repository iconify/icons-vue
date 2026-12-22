<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-gjhi12p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-search-fill-sharp" /></template>
<style>
.d-gjhi12p {
  fill: currentColor;
  d: path("M2 20V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v16a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1m2-1h16V9H4Zm10.579-3.835l1.128 1.128a.999.999 0 1 1-1.414 1.414l-1.128-1.128a3.5 3.5 0 1 1 1.414-1.414M10 13.5a1.5 1.5 0 1 0 3.001-.001A1.5 1.5 0 0 0 10 13.5");
}

</style>
