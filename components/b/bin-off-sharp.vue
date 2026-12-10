<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ed21dx0fr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:bin-off-sharp" /></template>
<style>
.ed21dx0fr {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9 2L15 2M3 7L7 7M11.6569 7L21 7M18 18L18 22L6 22L6 7L7 7M11.6569 7L18 7L18 13.3431M1.7071 1.7071L22.2929 22.2929");
}

</style>
