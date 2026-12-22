<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xzeah6bgf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-check-corner-fill-sharp" /></template>
<style>
.xzeah6bgf {
  fill: currentColor;
  d: path("m12.659 2.247l8 7c.217.19.341.465.341.753v2.122a1 1 0 0 1-.75.968a2.96 2.96 0 0 0-1.375.785l-1.293 1.293a1 1 0 0 1-1.175.177a3.006 3.006 0 0 0-3.532 4.78l.168.168A1 1 0 0 1 12.336 22H4a1 1 0 0 1-1-1V10c0-.288.124-.563.341-.753l8-7c.378-.329.94-.329 1.318 0m3.048 15.046L17 18.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414");
}

</style>
