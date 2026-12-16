<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="glfv84wuw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:opnsense-alt" /></template>
<style>
.glfv84wuw {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M38.5 5.5h-29c-2.216 0-4 1.784-4 4m4 33h29c2.216 0 4-1.784 4-4m-33 4h-4v-4M9 31h9.49M5.5 38.5L18.49 31M38.5 5.5h4v4M39 17h-9.49M42.5 9.5L29.51 17M9 17h9.49M5.5 9.5L18.49 17M39 31h-9.49m12.99 7.5L29.51 31M13.5 11.5h21m-21 25h21M5.5 24H19m0 0l-6.75-3.897M19 24l-6.75 3.897M42.5 24H29m0 0l6.75-3.897M29 24l6.75 3.897");
}

</style>
