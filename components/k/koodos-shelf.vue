<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="tu_dpuxbq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:koodos-shelf" /></template>
<style>
.tu_dpuxbq {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M5.5 42.364h31.084a4.475 4.475 0 0 0 4.475-4.475V19.255a4.475 4.475 0 0 0-4.475-4.476H23.292a4.61 4.61 0 0 0 0 9.22h1.416a4.61 4.61 0 0 1 0 9.22H11.416a4.475 4.475 0 0 1-4.475-4.474V10.111a4.475 4.475 0 0 1 4.475-4.475H42.5");
}

</style>
