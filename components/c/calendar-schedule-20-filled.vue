<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="dv2d4nfdu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:calendar-schedule-20-filled" /></template>
<style>
.dv2d4nfdu {
  fill: currentColor;
  d: path("M17 14.5a2.5 2.5 0 0 1-2.5 2.5h-9A2.5 2.5 0 0 1 3 14.5V7h14zM10.5 12a.5.5 0 0 0 0 1h3a.5.5 0 0 0 0-1zm-4-2a.5.5 0 0 0 0 1h5a.5.5 0 0 0 0-1zm8-7A2.5 2.5 0 0 1 17 5.5V6H3v-.5A2.5 2.5 0 0 1 5.5 3z");
}

</style>
