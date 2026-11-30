<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ypm123edv"/><path class="b-mqndx4e"/><path class="ayo73pbzj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="solar:heart-off-linear" /></template>
<style>
.ayo73pbzj {
  d: path("M2 2L22 22");
}

.b-mqndx4e {
  d: path("M6.7793 3.32371C8.425 3.11711 10.2851 3.71891 12 5.50061C16.4998 0.825408 22 4.27411 22 9.13701C22 11.8983 20.7041 13.9271 19.0453 15.5897");
}

.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.ypm123edv {
  d: path("M17.2137 17.2137C16.4731 17.8113 15.7263 18.3685 15.0383 18.9108C14 19.7293 13 20.4999 12 20.4999C11 20.4999 10 19.7293 8.9617 18.9108C6.0194 16.5913 2 14 2 9.13699C2 7.14169 2.926 5.38449 4.3289 4.32889");
}

</style>
