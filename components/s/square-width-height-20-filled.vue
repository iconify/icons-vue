<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="jzk0i-lge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:square-width-height-20-filled" /></template>
<style>
.jzk0i-lge {
  fill: currentColor;
  d: path("M4.5 6a.5.5 0 0 1 0 1H4v10h.5a.5.5 0 0 1 0 1h-2a.5.5 0 0 1 0-1H3V7h-.5a.5.5 0 0 1 0-1zm11 0A2.5 2.5 0 0 1 18 8.5v7a2.5 2.5 0 0 1-2.5 2.5h-7A2.5 2.5 0 0 1 6 15.5v-7A2.5 2.5 0 0 1 8.5 6zm2-4a.5.5 0 0 1 .5.5v2a.5.5 0 0 1-1 0V4H7v.5a.5.5 0 0 1-1 0v-2a.5.5 0 0 1 1 0V3h10v-.5a.5.5 0 0 1 .5-.5");
}

</style>
