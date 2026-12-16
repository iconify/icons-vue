<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="wazkp6ruh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:victoria-launcher" /></template>
<style>
.wazkp6ruh {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M39.828 5.858a3.616 3.616 0 0 0-4.826 1.698L24 30.514L12.998 7.556a3.618 3.618 0 0 0-6.526 3.128l14.263 29.76a3.62 3.62 0 0 0 6.53 0l14.263-29.76a3.62 3.62 0 0 0-1.7-4.826");
}

</style>
