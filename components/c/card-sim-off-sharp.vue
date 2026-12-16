<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nm-v74uby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:card-sim-off-sharp" /></template>
<style>
.nm-v74uby {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6.6569 2L14 2L19 7L19 14.3431M19 19L19 22L5 22L5 5M15 15L15 18L9 18L9 12L12 12M1.7071 1.7071L22.2929 22.2929");
}

</style>
