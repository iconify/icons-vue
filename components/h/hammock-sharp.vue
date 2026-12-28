<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kocmthbvc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:hammock-sharp" /></template>
<style>
.kocmthbvc {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4.5656 3.3297L5.5 6L2 11.5C2 16.1944 6.4772 20 12 20C17.5228 20 22 16.1944 22 11.5L18.5 6L19.4344 3.3297M2 11.5L10 11.5C10.6 13.9 12.1 15.5 14.6 15.5L20.8233 15.5M5.5 6L10 11.5M18.5 6L14.4 11.5L22 11.5");
}

</style>
