<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="zmcrt0bhb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:just-social" /></template>
<style>
.zmcrt0bhb {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m11 27.25l19.5-19.5l13 13L24 40.25L4.5 20.75l13-13L37 27.25m-26-13l19.5 19.5m6.5-19.5l-19.5 19.5");
}

</style>
