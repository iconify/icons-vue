<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="je09_jb1b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:logstash" /></template>
<style>
.je09_jb1b {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M27 29.5h11c.554 0 1 .446 1 1v11c0 .554-.446 1-1 1H27c-.554 0-1-.446-1-1v-11c0-.554.446-1 1-1m-5 13a13 13 0 0 1-13-13h13zM9 5.5a13 13 0 0 1 13 13m0 0v11M9 5.5v24");
}

</style>
