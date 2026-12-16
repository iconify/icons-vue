<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="c5e0dzhcm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:create-shortcut" /></template>
<style>
.c5e0dzhcm {
  fill: none;
  stroke: currentColor;
  stroke-dashoffset: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m23.625 20.924l-9.09-4.51L42.8 10.232l-14.423 25.08l-1.557-10.027L5.201 37.768Z");
}

</style>
