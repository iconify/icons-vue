<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sfhdqshkk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:voicemail-off" /></template>
<style>
.sfhdqshkk {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 12C10 14.2091 8.2091 16 6 16C3.7909 16 2 14.2091 2 12C2 9.7909 3.7909 8 6 8C8.2091 8 10 9.7909 10 12ZM15.0052 9.3483C15.738 8.5213 16.8081 8 18 8C20.2091 8 22 9.7909 22 12C22 13.1919 21.4787 14.262 20.6517 14.9948M6 16L16 16M2 2L22 22");
}

</style>
