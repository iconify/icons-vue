<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fp_usf52f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:file-dashed-minus-sharp-fill" /></template>
<style>
.fp_usf52f {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 7L4 2L10.5 2M20 8L14 2L14 8ZM11 22L4 22L4 17M4 14.5L4 9.5M13 19L21 19");
}

</style>
