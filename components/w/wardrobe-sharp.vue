<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cjgltpb4q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:wardrobe-sharp" /></template>
<style>
.cjgltpb4q {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M1 2L23 2M4 2L4 20L20 20L20 2M12 2L12 15M4 15L20 15M8 7L8 11M16 7L16 11M7 20L7 23M17 20L17 23");
}

</style>
