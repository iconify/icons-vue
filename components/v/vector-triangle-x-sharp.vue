<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oo73amt8c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-triangle-x-sharp" /></template>
<style>
.oo73amt8c {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 2L7 2L7 7L2 7L2 2ZM17 2L22 2L22 7L17 7L17 2ZM2 17L7 17L7 22L2 22L2 17ZM7 4.5L17 4.5M4.5 7L4.5 17M15.7071 15.7071L22.2929 22.2929M22.2929 15.7071L15.7071 22.2929");
}

</style>
