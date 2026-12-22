<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y40oecb0m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-minus-corner-fill-round" /></template>
<style>
.y40oecb0m {
  fill: currentColor;
  d: path("M16.521 14H15a3.002 3.002 0 0 0-2.321 4.91a1 1 0 0 1-.117 1.391a20 20 0 0 1-2.006 1.53a1 1 0 0 1-1.111.001a20 20 0 0 1-2.482-1.956C4.192 17.322 2.001 13.878 2 10a7.98 7.98 0 0 1 2.343-5.657A8 8 0 0 1 18 10c0 1.124-.179 2.24-.528 3.308a1 1 0 0 1-.951.692M7.236 7.832a3 3 0 1 0 5.527 2.335a3 3 0 0 0-5.527-2.335M21 16a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2Z");
}

</style>
