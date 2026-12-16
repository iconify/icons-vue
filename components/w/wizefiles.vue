<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="guu17cc4p"/><path class="rwgfv7bnv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:wizefiles" /></template>
<style>
.guu17cc4p {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24.015 37.641H7.5a3 3 0 0 1-3-3v-25a3 3 0 0 1 3-3h8.718a4 4 0 0 1 2.325.745l4.914 3.51a4 4 0 0 0 2.325.745H40.5a3 3 0 0 1 3 3v2.922");
}

.rwgfv7bnv {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M25.808 25.381h5.136c.63 0 1.14-.51 1.14-1.141v-5.136h10.272c.63 0 1.142.511 1.142 1.141v19.973c0 .63-.511 1.141-1.142 1.141H26.95c-.63 0-1.141-.511-1.141-1.141zm6.277-6.277l-6.277 6.277");
}

</style>
