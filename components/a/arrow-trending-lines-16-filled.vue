<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="nnbanl4cr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:arrow-trending-lines-16-filled" /></template>
<style>
.nnbanl4cr {
  fill: currentColor;
  d: path("M3.25 11a.75.75 0 0 1 .75.75v1.5a.75.75 0 0 1-1.5 0v-1.5a.75.75 0 0 1 .75-.75m3-3a.75.75 0 0 1 .75.75v4.5a.75.75 0 0 1-1.5 0v-4.5A.75.75 0 0 1 6.25 8m3 2a.75.75 0 0 1 .75.75v2.5a.75.75 0 0 1-1.5 0v-2.5a.75.75 0 0 1 .75-.75m3-3a.75.75 0 0 1 .75.75v5.5a.75.75 0 0 1-1.5 0v-5.5a.75.75 0 0 1 .75-.75m1-5a.75.75 0 0 1 .75.75v2.5a.75.75 0 0 1-1.5 0v-.69l-2.47 2.47a.75.75 0 0 1-1.06 0L7 5.06L3.28 8.78a.75.75 0 1 1-1.06-1.06l4.25-4.25a.74.74 0 0 1 1.06 0L9.5 5.44l1.94-1.94h-.69a.75.75 0 0 1 0-1.5z");
}

</style>
