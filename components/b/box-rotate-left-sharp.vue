<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mb1ie1a6u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:box-rotate-left-sharp" /></template>
<style>
.mb1ie1a6u {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 3L17.75 5.7569L17.75 12.1261L12 14.883L6.25 12.1261L6.25 5.7569ZM6.25 5.7569L12 8.6319L17.75 5.7569M12 8.6319L12 14.883M22.2736 16.5766C19.6969 19.3004 16.1441 20.8894 12.3961 20.9945C8.6482 21.0995 5.012 19.7119 2.2868 17.1367M7.1421 16.8579L2 16.8579L2 22");
}

</style>
