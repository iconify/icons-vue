<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":12,"height":12};
const content = `<path class="m10rewbva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:open-dialog-12-filled" /></template>
<style>
.m10rewbva {
  fill: currentColor;
  d: path("M5.22 5.22a.75.75 0 0 1 1.06 0L8.5 7.44V6.25a.75.75 0 0 1 1.5 0v3a.75.75 0 0 1-.75.75h-3a.75.75 0 0 1 0-1.5h1.19L5.22 6.28a.75.75 0 0 1 0-1.06M8.25 2a.75.75 0 0 1 0 1.5h-4a.75.75 0 0 0-.75.75v4a.75.75 0 0 1-1.5 0v-4A2.25 2.25 0 0 1 4.25 2z");
}

</style>
