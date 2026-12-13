<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="thsgn1bdb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:shader-sharp" /></template>
<style>
.thsgn1bdb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3L21 3L21 21L3 21L3 3ZM3 9C6 6.4 9 6.4 12 9C15 11.6 18 11.6 21 9M3 15C6 12.4 9 12.4 12 15C15 17.6 18 17.6 21 15");
}

</style>
