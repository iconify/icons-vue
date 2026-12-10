<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="aa3q_7btl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:calendar-week-16-filled" /></template>
<style>
.aa3q_7btl {
  fill: currentColor;
  d: path("M14 6v5.5a2.5 2.5 0 0 1-2.5 2.5h-7A2.5 2.5 0 0 1 2 11.5V6zm-8.752 4a.748.748 0 1 0 0 1.497a.748.748 0 0 0 0-1.497M8 10a.748.748 0 1 0 0 1.497A.748.748 0 0 0 8 10m0-2.5a.748.748 0 1 0 0 1.497A.748.748 0 0 0 8 7.5m2.748 0a.748.748 0 1 0 0 1.497a.748.748 0 0 0 0-1.497M11.5 2A2.5 2.5 0 0 1 14 4.5V5H2v-.5A2.5 2.5 0 0 1 4.5 2z");
}

</style>
