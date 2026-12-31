<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="bpn6g8bnp"/><path class="fqbsvl7vr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:printer-off-duotone-sharp" /></template>
<style>
.bpn6g8bnp {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M17 17H3V7h4Zm4-10v8l-8-8Z");
}

.fqbsvl7vr {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 17H3V7h4m6 0h8v8M9 3h9v4m0 11v3H6v-6h9M2 2l20 20");
}

.ft5dv1b6b {
  fill: none;
}

</style>
