<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mhrxphbph"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:type-on-path-sharp-two-tone" /></template>
<style>
.mhrxphbph {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2.9809 10.8803L2.0003 7.4018L13.3628 4.0005L14.3729 6.9867M7.6109 5.7209L11.0248 15.815M1.7693 20.1319L2 20C9 16 15 14 22 14L23 14");
}

</style>
