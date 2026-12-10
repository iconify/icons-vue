<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="hm86ojs_z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:divider-horizontal-text-16-filled" /></template>
<style>
.hm86ojs_z {
  fill: currentColor;
  d: path("M11.25 13a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5zm0-3a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5zm2-3a.75.75 0 0 1 0 1.5H2.75a.75.75 0 0 1 0-1.5zm-2-3a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5zm0-3a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5z");
}

</style>
