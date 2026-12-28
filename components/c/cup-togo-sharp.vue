<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l6d-0qb3n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:cup-togo-sharp" /></template>
<style>
.l6d-0qb3n {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5.4 7L6.8 2L17.2 2L18.6 7M3 7L21 7M4.7 7L6.7 22L17.3 22L19.3 7M5.2333 11L18.7667 11M6.0333 17L17.9667 17M9.7444 11L10.0111 17M14.2556 11L13.9889 17");
}

</style>
