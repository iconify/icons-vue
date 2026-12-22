<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="baeozibda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-return-corner-fill" /></template>
<style>
.baeozibda {
  fill: currentColor;
  d: path("M22 7v1H2V7a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3m0 3v1a1 1 0 0 1-1 1h-4.011a3 3 0 0 0-2.114.875l-3 3A3 3 0 0 0 11 17.988v.03q-.002.373.09.734A1 1 0 0 1 10.121 20H5a3 3 0 0 1-3-3v-7Zm-12 5v-.009A1 1 0 0 0 9 14H7a1 1 0 0 0 0 2h2a1 1 0 0 0 1-1m12 0v1a3 3 0 0 1-3 3h-2.586l1.293 1.293a.999.999 0 1 1-1.414 1.414l-3-3a1 1 0 0 1 0-1.414l3-3a.999.999 0 1 1 1.414 1.414L16.414 17H19a1 1 0 0 0 1-1v-1a1 1 0 0 1 2 0");
}

</style>
