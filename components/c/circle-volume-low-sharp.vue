<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gn_qxr33z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:circle-volume-low-sharp" /></template>
<style>
.gn_qxr33z {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 2C17.5228 2 22 6.47715 22 12C22 17.5228 17.5228 22 12 22C6.47715 22 2 17.5228 2 12C2 6.47715 6.47715 2 12 2ZM6.5 10L8.5 10L12 6.5L12 17.5L8.5 14L6.5 14L6.5 10ZM15.7273 7.9361L16 8.2251C16.9634 9.2459 17.5 10.5964 17.5 12C17.5 13.4036 16.9634 14.7541 16 15.7749L15.7273 16.0639");
}

</style>
