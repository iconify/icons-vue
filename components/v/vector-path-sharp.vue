<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s5xaz1b-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-path-sharp" /></template>
<style>
.s5xaz1b-u {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M17 2L22 2L22 7L17 7L17 2ZM2 17L7 17L7 22L2 22L2 17ZM17 4.5L4.5 4.5L4.5 17");
}

</style>
