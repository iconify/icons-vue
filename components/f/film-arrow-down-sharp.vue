<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tzb97pyyv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:film-arrow-down-sharp" /></template>
<style>
.tzb97pyyv {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 13L20 13L20 22L2 22L2 4L10 4M7 4L7 22M15 13L15 22M2 8.5L7 8.5M2 17.5L7 17.5M15 17.5L20 17.5M19 1L19 8M15.7071 4.7071L19 8L22.2929 4.7071");
}

</style>
