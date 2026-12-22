<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dbcpdmezq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-dot-corner-fill-sharp" /></template>
<style>
.dbcpdmezq {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h3a1 1 0 0 1 1 1v3H3V5a1 1 0 0 1 1-1h3V3a1 1 0 0 1 2 0Zm-6 6h18v1.285a1 1 0 0 1-1.286.958a6.006 6.006 0 0 0-7.141 8.329A1 1 0 0 1 11.669 22H4a1 1 0 0 1-1-1Zm11 8a4 4 0 1 1 8 0a4 4 0 0 1-8 0m2 0a2 2 0 1 0 3.999.001A2 2 0 0 0 16 18");
}

</style>
