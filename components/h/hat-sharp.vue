<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kxqe-ibgl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hat-sharp" /></template>
<style>
.kxqe-ibgl {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 12.64L8 6l4 2l4-2l2 6.64M12 12c5 0 9 1 9 3s-4 3-9 3s-9-1-9-3s4-3 9-3");
}

</style>
