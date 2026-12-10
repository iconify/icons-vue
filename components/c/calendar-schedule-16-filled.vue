<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="vtkcxmbhn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:calendar-schedule-16-filled" /></template>
<style>
.vtkcxmbhn {
  fill: currentColor;
  d: path("M14 11.5a2.5 2.5 0 0 1-2.5 2.5h-7A2.5 2.5 0 0 1 2 11.5V6h12zM8.5 10a.5.5 0 0 0 0 1h2a.5.5 0 0 0 0-1zm-3-2a.5.5 0 0 0 0 1H9a.5.5 0 0 0 0-1zm6-6A2.5 2.5 0 0 1 14 4.5V5H2v-.5A2.5 2.5 0 0 1 4.5 2z");
}

</style>
