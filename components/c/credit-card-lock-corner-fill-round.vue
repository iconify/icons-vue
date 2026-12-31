<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t8bk6fb_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-lock-corner-fill-round" /></template>
<style>
.t8bk6fb_t {
  fill: currentColor;
  d: path("M21.901 8H2.099A5.01 5.01 0 0 1 7 4h10a5.01 5.01 0 0 1 4.901 4M2 10h19.5a.5.5 0 0 1 0 1H18a4.99 4.99 0 0 0-5.002 4.721a1 1 0 0 1-.164.497a5 5 0 0 0-.834 2.78A1 1 0 0 1 11.002 20H7a5 5 0 0 1-5-5Zm17 12h-2a3 3 0 0 1-2-5.236V16a3 3 0 1 1 6 0v.764A3 3 0 0 1 19 22m-8-8H7a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2m8 2a1 1 0 0 0-2 0Zm-2 4h2a1 1 0 0 0 0-2h-2a1 1 0 0 0 0 2");
}

</style>
