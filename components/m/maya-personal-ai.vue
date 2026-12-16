<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="sxnqspd1z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:maya-personal-ai" /></template>
<style>
.sxnqspd1z {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M41.878 7.89a2.391 2.391 0 0 1-4.783.001a2.39 2.39 0 0 1 4.783-.001M22.933 42.5c9.284 0 16.81-7.491 16.81-16.733S32.217 9.034 22.933 9.034s-16.81 7.49-16.81 16.733c0 2.944.855 6.341 2.424 8.67l-1.619 3.925c3.84 2.576 8.322 4.138 16.005 4.138");
}

</style>
