<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e6ne-eb8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-minus-corner-fill-sharp" /></template>
<style>
.e6ne-eb8g {
  fill: currentColor;
  d: path("M21 13a1 1 0 0 1-1 1h-5a3 3 0 0 0-2.493 1.323a3.004 3.004 0 0 0 .993 4.282a1 1 0 0 1 .5.866V21a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V10c0-.288.124-.563.341-.753l8-7c.378-.329.94-.329 1.318 0l8 7c.217.19.341.465.341.753Zm-6 3h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
