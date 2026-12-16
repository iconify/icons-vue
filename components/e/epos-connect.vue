<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="eqrd7pbom"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:epos-connect" /></template>
<style>
.eqrd7pbom {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.5 9.22H17.726M42.5 24H17.726M42.5 38.78H17.726m-.011-7.384H5.5m12.215-14.792H5.5");
}

</style>
