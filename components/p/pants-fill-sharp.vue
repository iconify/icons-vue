<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eje3o51xb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pants-fill-sharp" /></template>
<style>
.eje3o51xb {
  fill: currentColor;
  d: path("M18 2a1 1 0 0 1 1 1v3H5V3a1 1 0 0 1 1-1Zm1.153 6l1.837 12.859A1 1 0 0 1 20 22h-6a1 1 0 0 1-.976-.783L12 16.61l-1.024 4.607A1 1 0 0 1 10 22H4a.998.998 0 0 1-.99-1.141L4.847 8Z");
}

</style>
