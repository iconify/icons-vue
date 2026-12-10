<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="z3985-sad"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:row-three-focus-bottom-person-20-regular" /></template>
<style>
.z3985-sad {
  fill: currentColor;
  d: path("M17.5 14a1.5 1.5 0 0 1 1.5 1.5c0 1.245-1 2.5-3.5 2.5S12 16.75 12 15.5a1.5 1.5 0 0 1 1.5-1.5zm-4.227-.99A2.5 2.5 0 0 0 11 15.5c0 .512.118 1.027.367 1.5H6a2 2 0 1 1 0-4h7.266zM15.5 9a2 2 0 1 1 0 4a2 2 0 0 1 0-4M14 8c.236 0 .462.042.672.117A3 3 0 0 0 13.269 9H6a1 1 0 0 0 0 2h6.5c0 .351.063.687.174 1H6a2 2 0 1 1 0-4zm0-5a2 2 0 1 1 0 4H6a2 2 0 1 1 0-4zM6 4a1 1 0 0 0 0 2h8a1 1 0 1 0 0-2z");
}

</style>
