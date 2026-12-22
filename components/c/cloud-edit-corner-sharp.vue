<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s43m1807e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-edit-corner-sharp" /></template>
<style>
.s43m1807e {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 19H7A5 5 0 0 1 7 9c1.912-6.693 10.223-6.072 10.949.987M14 21v-3l4-4l3 3l-4 4Z");
}

</style>
