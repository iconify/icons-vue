<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="opb0j_b1i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:receipt-round" /></template>
<style>
.opb0j_b1i {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 3h4a4 4 0 0 1 4 4v13c0 .46-.483.758-.894.553l-2.659-1.33a1 1 0 0 0-.894 0l-3.106 1.553a1 1 0 0 1-.894 0l-3.106-1.552a1 1 0 0 0-.894 0l-2.659 1.329A.618.618 0 0 1 4 20V7a4 4 0 0 1 4-4zM8 7h8m-8 4h8m-8 4h4");
}

</style>
