<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d15yiehvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:align-horizontal-justify-center" /></template>
<style>
.d15yiehvx {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 6H6C7.1046 6 8 6.8954 8 8V16C8 17.1046 7.1046 18 6 18H5C3.8954 18 3 17.1046 3 16V8C3 6.8954 3.8954 6 5 6ZM12 2V22M18 6H19C20.1046 6 21 6.8954 21 8V16C21 17.1046 20.1046 18 19 18H18C16.8954 18 16 17.1046 16 16V8C16 6.8954 16.8954 6 18 6Z");
}

</style>
