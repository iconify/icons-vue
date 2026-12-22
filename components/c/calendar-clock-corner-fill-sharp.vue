<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x96yawjwn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-clock-corner-fill-sharp" /></template>
<style>
.x96yawjwn {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h3a1 1 0 0 1 1 1v3H3V5a1 1 0 0 1 1-1h3V3a1 1 0 0 1 2 0Zm-6 6h17.5a.5.5 0 0 1 0 1H18a7 7 0 0 0-6.496 9.625A1 1 0 0 1 10.577 22H4a1 1 0 0 1-1-1Zm10 8a5 5 0 1 1 10.001.001A5 5 0 0 1 13 18m2 0a3 3 0 1 0 6 0a3 3 0 0 0-6 0m4-1a1 1 0 0 1 0 2h-1a1 1 0 0 1-1-1v-1a1 1 0 0 1 2 0");
}

</style>
