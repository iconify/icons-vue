<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="oum5w_r7i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:debian" /></template>
<style>
.oum5w_r7i {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M30.834 15.125a5.08 5.08 0 0 0-3.246-1.358c-3.467 0-6.533 3.666-6.533 6.8a7.603 7.603 0 0 0 7.933 7.733c5.38-.003 9.739-4.368 9.735-9.748q0-.093-.002-.185c0-6.334-2.496-13.867-12.733-13.867c-10.467 0-16.711 8.267-16.711 17.6c0 11.6 7.444 21.4 16.978 21.4");
}

</style>
