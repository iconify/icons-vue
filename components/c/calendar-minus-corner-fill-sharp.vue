<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dppa0kbfe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-minus-corner-fill-sharp" /></template>
<style>
.dppa0kbfe {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h3a1 1 0 0 1 1 1v3H3V5a1 1 0 0 1 1-1h3V3a1 1 0 0 1 2 0Zm12 9a1 1 0 0 1-1 1h-5a3 3 0 0 0-2.493 1.323a3.004 3.004 0 0 0 .993 4.282a1 1 0 0 1 .5.866V21a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V10h18Zm-6 3h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
