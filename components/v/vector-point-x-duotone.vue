<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="t3w246bes"/><path class="f8874fuon"/><path class="kqudk9bcx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-point-x-duotone" /></template>
<style>
.f8874fuon {
  fill: currentColor;
  d: path("M9 5L13 5C14.1046 5 15 5.8954 15 7L15 11C15 12.1046 14.1046 13 13 13L9 13C7.8954 13 7 12.1046 7 11L7 7C7 5.8954 7.8954 5 9 5Z");
  stroke: none;
}

.kqudk9bcx {
  d: path("M16 15L22 21M22 15L16 21");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.t3w246bes {
  stroke-opacity: 0.4;
  d: path("M2 17C2 13 4.5 9 8 9M14 9C18 9 22 7 22 3");
}

</style>
