<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gm7kh01kf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:sd-card-sharp" /></template>
<style>
.gm7kh01kf {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 7L8 2L21 2L21 22L3 22L3 7ZM9 6.25L9 12M13 6.25L13 12M17 6.25L17 12");
}

</style>
