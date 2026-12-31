<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bhiojgbsb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bucket-fill-sharp" /></template>
<style>
.bhiojgbsb {
  fill: currentColor;
  d: path("M21 9a1 1 0 0 1 0 2h-1.165l-1.851 10.179A1 1 0 0 1 17 22H7c-.483 0-.897-.346-.984-.821L4.165 11H3a1 1 0 0 1 0-2h1.061a8.002 8.002 0 0 1 15.878 0Zm-3.082 0A6.002 6.002 0 0 0 6.082 9Z");
}

</style>
