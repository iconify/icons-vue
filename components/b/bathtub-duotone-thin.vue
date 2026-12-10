<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t6icjz88u"/><path class="as-9e0bit"/><path class="jnpf6fbqg"/><path class="nfoii3b3c"/><path class="gwnb14bji"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:bathtub-duotone-thin" /></template>
<style>
.as-9e0bit {
  d: path("M3 8.5h18v4a4 4 0 0 1 -4 4H7a4 4 0 0 1 -4 -4Z");
}

.gwnb14bji {
  d: path("M3 8.5v-4");
}

.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.jnpf6fbqg {
  d: path("M6 16v2.5");
}

.nfoii3b3c {
  d: path("M18 16v2.5");
}

.t6icjz88u {
  fill: currentColor;
  d: path("M3 8.5h18v4a4 4 0 0 1 -4 4H7a4 4 0 0 1 -4 -4Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
