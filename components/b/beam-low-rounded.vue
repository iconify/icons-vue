<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uxigi4m9o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-symbols-light:beam-low-rounded" /></template>
<style>
.uxigi4m9o {
  fill: currentColor;
  d: path("M20 12q0 .212-.01.444q-.01.233-.015.467q-.03.622-.474 1.052t-1.067.472l-12.713.798q-.709.05-1.215-.43Q4 14.324 4 13.617v-3.253q0-.707.506-1.186q.506-.48 1.215-.43l12.714.798q.62.041 1.06.474q.44.432.48 1.05q.006.253.016.486q.009.233.009.444");
}

</style>
