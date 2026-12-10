<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ieh3s1z2p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:divider-horizontal-text-24-regular" /></template>
<style>
.ieh3s1z2p {
  fill: currentColor;
  d: path("M16.75 19a.75.75 0 0 1 0 1.5h-9.5a.75.75 0 0 1 0-1.5zm0-4a.75.75 0 0 1 0 1.5h-9.5a.75.75 0 0 1 0-1.5zm3.5-4a.75.75 0 0 1 0 1.5H3.75a.75.75 0 0 1 0-1.5zm-3.5-4a.75.75 0 0 1 0 1.5h-9.5a.75.75 0 0 1 0-1.5zm0-4a.75.75 0 0 1 0 1.5h-9.5a.75.75 0 0 1 0-1.5z");
}

</style>
