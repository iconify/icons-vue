<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kp0z32hdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:arrow-sort-down-lines-24-light" /></template>
<style>
.kp0z32hdd {
  fill: currentColor;
  d: path("M17.5 2a.5.5 0 0 1 .5.5v17.793l3.146-3.146a.5.5 0 1 1 .707.707l-4 4a.5.5 0 0 1-.707 0l-4-4a.5.5 0 1 1 .707-.707L17 20.293V2.5a.5.5 0 0 1 .5-.5m-4 11a.5.5 0 0 1 0 1h-3a.5.5 0 0 1 0-1zm0-4a.5.5 0 0 1 0 1h-7a.5.5 0 0 1 0-1zm0-4a.5.5 0 0 1 0 1h-11a.5.5 0 0 1 0-1z");
}

</style>
