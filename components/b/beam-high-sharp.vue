<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i-ipr9b3r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-symbols:beam-high-sharp" /></template>
<style>
.i-ipr9b3r {
  fill: currentColor;
  d: path("M21 12q0 2.725-.712 5.175t-1.963 4L3 15.7V8.3l15.325-5.475q1.25 1.55 1.963 4T21 12");
}

</style>
