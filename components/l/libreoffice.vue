<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="k4p44o-1c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:libreoffice" /></template>
<style>
.k4p44o-1c {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m38.91 20.105l-15-15a2 2 0 0 0-1.41-.59h-12a2 2 0 0 0-2 2v35a2 2 0 0 0 2 2h27a2 2 0 0 0 2-2v-20a2 2 0 0 0-.59-1.41m-9.02-14.6l8.59 8.59a.6.6 0 0 0 1-.42v-7.19a2 2 0 0 0-2-2h-7.17a.6.6 0 0 0-.42 1.02");
}

</style>
