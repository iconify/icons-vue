<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="fz_uf1b3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:epos-connect-alt" /></template>
<style>
.fz_uf1b3u {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.379 9.314H17.767m24.612 14.683H17.767M42.379 38.68H17.767m-.011-7.336H5.621M17.756 16.65H5.621M17.756 5.5v37");
}

</style>
