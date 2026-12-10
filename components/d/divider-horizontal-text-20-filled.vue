<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="ia81dl1-b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:divider-horizontal-text-20-filled" /></template>
<style>
.ia81dl1-b {
  fill: currentColor;
  d: path("M13.25 16a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5zm0-3.5a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5zm3-3.5a.75.75 0 0 1 0 1.5H3.75a.75.75 0 0 1 0-1.5zm-3-3.5a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5zm0-3.5a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5z");
}

</style>
