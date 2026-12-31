<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vt119pbyy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bluetooth-connected-fill-sharp" /></template>
<style>
.vt119pbyy {
  fill: currentColor;
  d: path("M8.707 7.293L11 9.586V4a1.002 1.002 0 0 1 1.707-.707l4 4a1 1 0 0 1 0 1.414L13.414 12l3.293 3.293a1 1 0 0 1 0 1.414l-4 4A1 1 0 0 1 11 20v-5.586l-2.293 2.293a.999.999 0 1 1-1.414-1.414L10.586 12L7.293 8.707a.999.999 0 1 1 1.414-1.414M13 6.414v3.172L14.586 8ZM3 11h3a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2m15 0h3a1 1 0 0 1 0 2h-3a1 1 0 0 1 0-2m-3.414 5L13 14.414v3.172Z");
}

</style>
