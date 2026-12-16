<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m1xyvp7ld"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:thumbs-up-off-sharp" /></template>
<style>
.m1xyvp7ld {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M18.7273 18.7273L17.5 22L2 22L2 10L8 10L8.4 8.4M9.2769 4.8924L10 2L15 2L16 10L22 10L19.8842 15.6421M8 10L8 22M1.7071 1.7071L22.2929 22.2929");
}

</style>
