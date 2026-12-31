<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="twgx5yp8p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bucket-fill" /></template>
<style>
.twgx5yp8p {
  fill: currentColor;
  d: path("M21 9a1 1 0 0 1 0 2h-1.165l-1.553 8.537A3 3 0 0 1 15.331 22H8.669a3 3 0 0 1-2.951-2.463L4.165 11H3a1 1 0 0 1 0-2h1.061a8.002 8.002 0 0 1 15.878 0Zm-3.082 0A6.002 6.002 0 0 0 6.082 9Z");
}

</style>
