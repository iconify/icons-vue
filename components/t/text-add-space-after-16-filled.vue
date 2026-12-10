<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="b0nnlkbje"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:text-add-space-after-16-filled" /></template>
<style>
.b0nnlkbje {
  fill: currentColor;
  d: path("M8 10a.75.75 0 0 1 .564.256l1.75 2a.75.75 0 0 1-1.128.988L8 11.89l-1.186 1.355a.75.75 0 0 1-1.128-.988l1.75-2l.056-.058A.75.75 0 0 1 8 10m5.25-3.5a.75.75 0 0 1 0 1.5H2.75a.75.75 0 0 1 0-1.5zm0-4a.75.75 0 0 1 0 1.5H2.75a.75.75 0 0 1 0-1.5z");
}

</style>
