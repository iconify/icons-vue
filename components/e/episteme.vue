<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="f_t683bhh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:episteme" /></template>
<style>
.f_t683bhh {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M4.5 25.947q11.702.648 17.553 9.755Q18.798 20.096 4.5 18.15v17.553h39V12.298q-19.5 0-21.447 23.404Q30.5 22.702 43.5 24");
}

</style>
