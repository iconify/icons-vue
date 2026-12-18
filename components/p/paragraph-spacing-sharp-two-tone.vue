<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="fcvz29b2j"/><path class="tl4hd6sjr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:paragraph-spacing-sharp-two-tone" /></template>
<style>
.fcvz29b2j {
  stroke-opacity: 0.4;
  d: path("M12 3L13 3L21 3L22 3M12 7L13 7L17 7L18 7M12 17L13 17L21 17L22 17M12 21L13 21L17 21L18 21");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.tl4hd6sjr {
  d: path("M6 3L6 21M2.7071 6.2929L3 6L6 3L9 6L9.2929 6.2929M2.7071 17.7071L3 18L6 21L9 18L9.2929 17.7071");
}

</style>
