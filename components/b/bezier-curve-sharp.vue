<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m_04jy4qi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:bezier-curve-sharp" /></template>
<style>
.m_04jy4qi {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 22L3 17C3 14.2386 5.2386 12 8 12M16 12C18.7614 12 21 9.7614 21 7L21 2M12 8L16 12L12 16L8 12L12 8Z");
}

</style>
