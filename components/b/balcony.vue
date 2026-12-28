<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u06p20p2c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:balcony" /></template>
<style>
.u06p20p2c {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 10L6 8C6 4.6863 8.6863 2 12 2C15.3137 2 18 4.6863 18 8L18 10M12 2L12 10M2 14L22 14M2 22L22 22M4 14L4 22M9 14L9 22M15 14L15 22M20 14L20 22");
}

</style>
