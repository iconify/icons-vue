<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="upeuy7b8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:geluidshuis" /></template>
<style>
.upeuy7b8k {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24.306 5.5v16.436c0-3.968 3.22-6.725 7.195-6.725a7.194 7.194 0 0 1 7.194 7.195v11.867m-16.767-19.47c-1.373-1.64-2.805-2.317-5.128-2.317c-4.152 0-7.495 3.327-7.495 7.46v4.85c0 4.132 3.343 7.46 7.495 7.46c3.758 0 6.853-2.726 7.407-6.307c.098-.726.098-1.205.098-1.599v10.644A7.506 7.506 0 0 1 16.8 42.5a7.48 7.48 0 0 1-5.308-2.199");
}

</style>
