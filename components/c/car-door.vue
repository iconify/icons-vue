<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l1qmo74bc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:car-door" /></template>
<style>
.l1qmo74bc {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 19L2 11L3.4488 4.561C3.6541 3.6484 4.4646 3 5.4 3L10.3361 3C11.0244 3 11.6917 3.2367 12.2262 3.6703L21.4451 11.1498C21.7961 11.4346 22 11.8625 22 12.3146L22 18C22 19.6569 20.6569 21 19 21L4 21C2.8954 21 2 20.1046 2 19ZM2 11L21.2 11M6 15L9 15");
}

</style>
