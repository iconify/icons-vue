<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ta6c2ebba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:expand-alt-duocolor-round" /></template>
<style>
.ta6c2ebba {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 3H3v4m0-4l6 6m8-6h4v4m0-4l-6 6m2 12h4v-4m0 4l-6-6m-8 6H3v-4m0 4l6-6");
}

</style>
