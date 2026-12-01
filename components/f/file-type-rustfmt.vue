<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<defs><linearGradient id="SVGJ5wdltNz" x1="2" x2="70" y1="2" y2="70" gradientTransform="translate(1.24 1.24)scale(.412)" gradientUnits="userSpaceOnUse"><stop offset="0" class="e8wx7xkpb"/><stop offset="1" class="ednd9_x4f"/></linearGradient></defs><rect fill="url(#SVGJ5wdltNz)" class="hhhibr8pd"/><path class="ajd7pykrd"/><path class="m84dygogw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-rustfmt" /></template>
<style>
.ajd7pykrd {
  fill: none;
  stroke: var(--svg-color--fff, #fff);
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-85px, 1.85px);
  d: path("M11.1 9.56H7.8v13.2h3.3m9.86-13.2h3.3v13.2h-3.3");
}

.e8wx7xkpb {
  stop-color: var(--svg-color--d85a37, #d85a37);
}

.ednd9_x4f {
  stop-color: var(--svg-color--a9361d, #a9361d);
}

.hhhibr8pd {
  width: 28px;
  height: 28px;
  x: 2px;
  y: 2px;
  rx: 7.82px;
}

.m84dygogw {
  stroke: var(--svg-color--fff, #fff);
  stroke-linecap: round;
  stroke-width: var(--svg-stroke-width--1-85px, 1.85px);
  d: path("M13.7 12.6h7.41m-7.41 3.71h5.78m-5.78 3.71h7.41");
}

</style>
