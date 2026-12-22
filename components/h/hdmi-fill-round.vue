<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gu5niubfs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hdmi-fill-round" /></template>
<style>
.gu5niubfs {
  fill: currentColor;
  d: path("M19 6a3 3 0 0 1 3 3v1.394a2.94 2.94 0 0 1-.504 1.665l-3.07 4.605A3 3 0 0 1 15.93 18H8.07a3 3 0 0 1-2.496-1.336l-3.07-4.605A2.94 2.94 0 0 1 2 10.394V9a3 3 0 0 1 3-3ZM8 12h8a1 1 0 0 0 0-2H8a1 1 0 0 0 0 2");
}

</style>
