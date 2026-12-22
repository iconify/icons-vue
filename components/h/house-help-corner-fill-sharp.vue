<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d2s9habig"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-help-corner-fill-sharp" /></template>
<style>
.d2s9habig {
  fill: currentColor;
  d: path("m12.659 2.247l8 7A1.001 1.001 0 0 1 20 11h-1.749l-.042-.001a5 5 0 0 0-1.967.313A4.985 4.985 0 0 0 13 15.941c-.012.401.059.799.208 1.171l1.406 3.517A.998.998 0 0 1 13.686 22H4a1 1 0 0 1-1-1V10c0-.288.124-.563.341-.753l8-7c.378-.329.94-.329 1.318 0M15 16a3 3 0 1 1 3 3a1 1 0 0 1 0-2a1.001 1.001 0 0 0 .707-1.707a1 1 0 0 0-1.094-.215A.99.99 0 0 0 17 16a1 1 0 0 1-2 0m3 4h.01a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2");
}

</style>
