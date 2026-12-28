<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="foowvnbih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:printer-3d-sharp" /></template>
<style>
.foowvnbih {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 2L16 2L16 7L13 10L11 10L8 7L8 2ZM1 4L8 4M16 4L23 4M7 14L17 14M5 18L19 18M3 22L21 22");
}

</style>
