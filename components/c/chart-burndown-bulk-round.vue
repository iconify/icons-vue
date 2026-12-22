<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ci1x_rbrb"/><path class="ny40tlb3g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-burndown-bulk-round" /></template>
<style>
.ci1x_rbrb {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 16a3 3 0 0 0 3 3h14a1 1 0 0 1 0 2H7a5 5 0 0 1-5-5V4a1 1 0 0 1 2 0Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.ny40tlb3g {
  d: path("M9.868 6a3 3 0 0 1 2.572 1.457l1.835 3.057a1 1 0 0 0 .857.486h.632a3 3 0 0 1 2.683 1.658l3.447 6.895a1 1 0 1 1-1.788.894l-3.448-6.894a1 1 0 0 0-.894-.553h-.632a3 3 0 0 1-2.572-1.457l-1.835-3.057A1 1 0 0 0 9.868 8H7a1 1 0 0 1 0-2Z");
}

</style>
