<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r0xh17bqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:navigation-alt-duocolor" /></template>
<style>
.r0xh17bqk {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m15 12l2.368 7.103a.828.828 0 0 1-1.157 1.003l-3.317-1.659a2 2 0 0 0-1.788 0l-3.317 1.659a.828.828 0 0 1-1.157-1.003l4.736-14.206c.202-.607 1.062-.607 1.264 0z");
}

</style>
