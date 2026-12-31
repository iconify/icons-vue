<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ke8i_2-3f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:wallet-minus-sharp" /></template>
<style>
.ke8i_2-3f {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 12L3 5C3 3.8954 3.8954 3 5 3L18 3L18 7L21 7L21 21L12 21M3 5C3 6.1046 3.8954 7 5 7L18 7M21 12L16 12L16 16L21 16M2 18L10 18");
}

</style>
