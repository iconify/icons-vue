<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="mjajxqb4m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:mornye" /></template>
<style>
.mjajxqb4m {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M12.736 31.907L24 43.17l11.264-11.263M24 43.17v-39M10.757 23.72V12.068M37.243 23.72V12.068");
}

</style>
