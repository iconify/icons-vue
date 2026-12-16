<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="xek-jvkll"/><path class="tdjtldu-n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:line-weight-fill" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.tdjtldu-n {
  fill: currentColor;
  d: path("M2 10C2 8.8954 2.8954 8 4 8L20 8C21.1046 8 22 8.8954 22 10C22 11.1046 21.1046 12 20 12L4 12C2.8954 12 2 11.1046 2 10ZM2 18C2 16.3431 3.3431 15 5 15L19 15C20.6569 15 22 16.3431 22 18C22 19.6569 20.6569 21 19 21L5 21C3.3431 21 2 19.6569 2 18Z");
  stroke: none;
}

.xek-jvkll {
  d: path("M3 4L21 4");
}

</style>
