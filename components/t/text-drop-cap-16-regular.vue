<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="p6qi0kj4s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:text-drop-cap-16-regular" /></template>
<style>
.p6qi0kj4s {
  fill: currentColor;
  d: path("M13.5 12a.5.5 0 0 1 0 1h-11a.5.5 0 0 1 0-1zM5 2.5a.5.5 0 0 1 .467.32l2.5 6.5a.5.5 0 0 1-.934.36L6.388 8H3.612l-.645 1.68a.5.5 0 0 1-.934-.36l2.5-6.5l.033-.069A.5.5 0 0 1 5 2.5M13.5 9a.5.5 0 0 1 0 1h-3a.5.5 0 0 1 0-1zM3.997 7h2.006L5 4.393zM13.5 6a.5.5 0 0 1 0 1h-3a.5.5 0 0 1 0-1zm0-3a.5.5 0 0 1 0 1h-3a.5.5 0 0 1 0-1z");
}

</style>
