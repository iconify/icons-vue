<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zr6zm7vqs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:shuttle-space-sharp" /></template>
<style>
.zr6zm7vqs {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 2C13.7339 2 14.6763 3.7863 15.3 5.5C15.71 6.6264 16 7.8006 16 9L16 12L21 19L21 20.5L16 20.5L16 22L8 22L8 20.5L3 20.5L3 19L8 12L8 9C8 7.8006 8.29 6.6264 8.7 5.5C9.3237 3.7863 10.2661 2 12 2ZM12 13.5L12 22");
}

</style>
