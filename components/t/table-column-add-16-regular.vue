<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="nrkt9lv8a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:table-column-add-16-regular" /></template>
<style>
.nrkt9lv8a {
  fill: currentColor;
  d: path("M11.5 7a4.5 4.5 0 1 1 0 9a4.5 4.5 0 0 1 0-9m-2-5A1.5 1.5 0 0 1 11 3.5v2.523q-.517.047-1 .185V6H6v4h.208a5.5 5.5 0 0 0-.185 1H6v1.5c0 .15.068.283.173.375c.101.394.247.77.429 1.125H6.5A1.5 1.5 0 0 1 5 12.5v-9A1.5 1.5 0 0 1 6.5 2zm2 7a.5.5 0 0 0-.5.5V11H9.5a.5.5 0 0 0 0 1H11v1.5a.5.5 0 0 0 1 0V12h1.5a.5.5 0 0 0 0-1H12V9.5a.5.5 0 0 0-.5-.5m-5-6a.5.5 0 0 0-.5.5V5h4V3.5a.5.5 0 0 0-.5-.5z");
}

</style>
