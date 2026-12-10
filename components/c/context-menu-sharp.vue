<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r3j_db4_i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:context-menu-sharp" /></template>
<style>
.r3j_db4_i {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14.17 7L21 7L21 21L7 21L7 14.17M10 12L18 12M10 16L18 16M5.7765 11.1775L3 3L11.1708 5.9127L7.7156 7.5859L5.7765 11.1775Z");
}

</style>
