<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="noc1krnmf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:box-face-top-sharp" /></template>
<style>
.noc1krnmf {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 2L22 6.8477L12 12L2 6.8477ZM2 10.7377L2 17.1523L12 22L22 17.1523L22 10.7377M12 15L12 22");
}

</style>
