<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="crl215lci"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:dishwasher-sharp" /></template>
<style>
.crl215lci {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 2L20 2L20 22L4 22L4 2ZM4 6H20M9.6 13.2L12 10L14.4 13.2C14.7895 13.7193 15 14.3509 15 15C15 16.6569 13.6569 18 12 18C10.3431 18 9 16.6569 9 15C9 14.3509 9.2105 13.7193 9.6 13.2Z");
}

</style>
