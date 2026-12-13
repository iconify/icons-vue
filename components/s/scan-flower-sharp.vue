<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lmokzabxq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:scan-flower-sharp" /></template>
<style>
.lmokzabxq {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 9L3 3L9 3M15 3L21 3L21 9M21 15L21 21L15 21M9 21L3 21L3 15M8 7L8 10C8 12.2091 9.7909 14 12 14C14.2091 14 16 12.2091 16 10L16 7L14 9.2L12 7L10 9.2L8 7ZM12 14L12 18");
}

</style>
