<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path clip-rule="evenodd" class="ch6-3obxy"/><path class="kkhrsib-h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:headlight-sharp-fill" /></template>
<style>
.ch6-3obxy {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M11 12V4C11 3.448 11.448 3 12 3H14C18.971 3 23 7.029 23 12C23 16.971 18.971 21 14 21H12C11.448 21 11 20.552 11 20V12Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.kkhrsib-h {
  d: path("M1 7H9M1 12H9M1 17H9");
}

</style>
