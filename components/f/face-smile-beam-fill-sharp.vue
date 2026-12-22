<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w686lubnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:face-smile-beam-fill-sharp" /></template>
<style>
.w686lubnu {
  fill: currentColor;
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12m5.091-3.595a2.6 2.6 0 0 0-1.014 1.21a1 1 0 0 0 1.846.77A.615.615 0 0 1 8.5 10c.257 0 .478.147.577.385a1 1 0 0 0 1.846-.77a2.623 2.623 0 0 0-3.832-1.21m7 0a2.6 2.6 0 0 0-1.014 1.21a1 1 0 0 0 1.846.77A.615.615 0 0 1 15.5 10c.257 0 .478.147.577.385a1 1 0 0 0 1.846-.77a2.623 2.623 0 0 0-3.832-1.21m-5.384 4.888a.999.999 0 1 0-1.414 1.414a6.653 6.653 0 0 0 9.414 0a1.002 1.002 0 0 0-1.414-1.414a4.656 4.656 0 0 1-6.586 0");
}

</style>
