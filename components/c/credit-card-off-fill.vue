<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="chqdyl9xs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-off-fill" /></template>
<style>
.chqdyl9xs {
  fill: currentColor;
  d: path("m3.707 1.293l19 19a.999.999 0 1 1-1.414 1.414l-1.755-1.755A3 3 0 0 1 19 20H5a3 3 0 0 1-3-3v-7h7.586l-2-2H2V7c0-1.204.717-2.291 1.825-2.761L2.293 2.707a.999.999 0 1 1 1.414-1.414M13.243 8l-4-4H19a3 3 0 0 1 3 3v1ZM22 10v6.757L15.243 10ZM7 16h4a1 1 0 0 0 0-2H7a1 1 0 0 0 0 2");
}

</style>
