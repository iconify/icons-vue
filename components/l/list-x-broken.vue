<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="zrz74tbgv"/><path class="qesyv5buv"/><path class="djbi_ub-i"/><path class="tnwts_9gl"/><path class="a2rh-x5uk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="solar:list-x-broken" /></template>
<style>
.a2rh-x5uk {
  d: path("M20 10L9.5 10M3 10H5.25");
}

.djbi_ub-i {
  d: path("M11 18H3");
}

.ipq1z-bjh {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.qesyv5buv {
  d: path("M11 14L3 14");
}

.tnwts_9gl {
  d: path("M3 6L13.5 6M20 6L17.75 6");
}

.zrz74tbgv {
  stroke-linejoin: round;
  d: path("M15 18.5L20 13.5M20 18.5L15 13.5");
}

</style>
