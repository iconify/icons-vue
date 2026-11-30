<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bn3p2hb8p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:type-on-path-two-tone" /></template>
<style>
.bn3p2hb8p {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2.7755 10.1516L2.4551 9.2043C2.1013 8.1579 2.6626 7.0228 3.709 6.669L11.2873 4.106C12.3337 3.7521 13.4687 4.3134 13.8226 5.3598L14.143 6.3071M7.4981 5.3875L11.0248 15.815M2 20C9 16 15 14 22 14");
}

</style>
