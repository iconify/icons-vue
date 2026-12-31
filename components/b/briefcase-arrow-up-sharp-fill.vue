<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path clip-rule="evenodd" class="n9dn2p18h"/><path class="q6oi0ob4m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:briefcase-arrow-up-sharp-fill" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.n9dn2p18h {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M22 6L22 18C22 18.5523 21.5523 19 21 19L3 19C2.4477 19 2 18.5523 2 18L2 6C2 5.4477 2.4477 5 3 5L21 5C21.5523 5 22 5.4477 22 6ZM11 12.4142L11 15L13 15L13 12.4142L14.5858 14L16 12.5858L12.7071 9.2929C12.5196 9.1054 12.2652 9 12 9C11.7348 9 11.4804 9.1054 11.2929 9.2929L8 12.5858L9.4142 14Z");
  stroke: none;
}

.q6oi0ob4m {
  d: path("M8.5 6L8.5 2L15.5 2L15.5 6M2 22L22 22");
}

</style>
