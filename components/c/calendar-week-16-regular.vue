<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="ge_-eeprx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:calendar-week-16-regular" /></template>
<style>
.ge_-eeprx {
  fill: currentColor;
  d: path("M11.5 2A2.5 2.5 0 0 1 14 4.5v7a2.5 2.5 0 0 1-2.5 2.5h-7A2.5 2.5 0 0 1 2 11.5v-7A2.5 2.5 0 0 1 4.5 2zM3 6v5.5A1.5 1.5 0 0 0 4.5 13h7a1.5 1.5 0 0 0 1.5-1.5V6zm2.248 4a.749.749 0 1 1 0 1.498a.749.749 0 0 1 0-1.498M8 10a.749.749 0 1 1 0 1.498A.749.749 0 0 1 8 10m0-2.5a.749.749 0 1 1 0 1.498A.749.749 0 0 1 8 7.5m2.748 0a.749.749 0 1 1 0 1.498a.749.749 0 0 1 0-1.498M4.5 3A1.5 1.5 0 0 0 3 4.5V5h10v-.5A1.5 1.5 0 0 0 11.5 3z");
}

</style>
