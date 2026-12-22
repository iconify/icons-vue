<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z8yy2lb4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hdmi-fill" /></template>
<style>
.z8yy2lb4t {
  fill: currentColor;
  d: path("M19 6a3 3 0 0 1 3 3v1.697c.003.395-.115.782-.336 1.11l-3.535 5.302a2 2 0 0 1-1.664.891h-8.93a2 2 0 0 1-1.664-.891l-3.535-5.302A1.96 1.96 0 0 1 2 10.697V9a3 3 0 0 1 3-3ZM8 12h8a1 1 0 0 0 0-2H8a1 1 0 0 0 0 2");
}

</style>
