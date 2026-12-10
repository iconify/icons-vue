<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="uu0a5nzjp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:panel-square-right-text-16-filled" /></template>
<style>
.uu0a5nzjp {
  fill: currentColor;
  d: path("M11.5 2A2.5 2.5 0 0 1 14 4.5v7a2.5 2.5 0 0 1-2.5 2.5h-7A2.5 2.5 0 0 1 2 11.5v-7A2.5 2.5 0 0 1 4.5 2zm-7 1A1.5 1.5 0 0 0 3 4.5v7A1.5 1.5 0 0 0 4.5 13H8V3zm6 7a.5.5 0 0 0 0 1h1a.5.5 0 0 0 0-1zm0-2.5a.5.5 0 0 0 0 1h1a.5.5 0 0 0 0-1zm0-2.5a.5.5 0 0 0 0 1h1a.5.5 0 0 0 0-1z");
}

</style>
