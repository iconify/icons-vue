<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u1dsy6b_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:satellite-fill-round" /></template>
<style>
.u1dsy6b_b {
  fill: currentColor;
  d: path("M10.146 7.268L9.414 8l.868.868a3 3 0 0 1 3.839.339l.672.672a3 3 0 0 1 .339 3.839l.868.868l.732-.732a2.5 2.5 0 0 1 3.536 0l.378.378a2.5 2.5 0 0 1 0 3.536l-2.878 2.878a2.5 2.5 0 0 1-3.536 0l-.378-.378a2.5 2.5 0 0 1 0-3.536l.732-.732l-.868-.868a3.01 3.01 0 0 1-3.436 0l-1.075 1.075a.999.999 0 1 1-1.414-1.414l1.075-1.075a3.01 3.01 0 0 1 0-3.436L8 9.414l-.732.732a2.5 2.5 0 0 1-3.536 0l-.378-.378a2.5 2.5 0 0 1 0-3.536l2.878-2.878a2.5 2.5 0 0 1 3.536 0l.378.378a2.5 2.5 0 0 1 0 3.536M10 22a7.98 7.98 0 0 1-5.657-2.343a8 8 0 0 1-1.714-2.543A7.9 7.9 0 0 1 2 14a1 1 0 0 1 2 0a5.98 5.98 0 0 0 1.757 4.243A5.98 5.98 0 0 0 10 20a1 1 0 0 1 0 2");
}

</style>
