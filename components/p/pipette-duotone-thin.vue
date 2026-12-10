<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s6g_s4bzw"/><path class="fu857bbhh"/><path class="mfr4pqbvz"/><path class="b_8aulbkb"/><path class="hu3i48bqd"/><path class="jm17a8avo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:pipette-duotone-thin" /></template>
<style>
.b_8aulbkb {
  d: path("m12 12 2 -2");
}

.fu857bbhh {
  fill: currentColor;
  d: path("M13 7.5a3.5 3.5 0 1 0 7 0 3.5 3.5 0 1 0 -7 0");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.hu3i48bqd {
  d: path("M13 7.5a3.5 3.5 0 1 0 7 0 3.5 3.5 0 1 0 -7 0");
}

.jm17a8avo {
  d: path("m6 18 -3 3");
}

.mfr4pqbvz {
  d: path("m10 10 4 4 -6 6 -4 -4Z");
}

.s6g_s4bzw {
  fill: currentColor;
  d: path("m10 10 4 4 -6 6 -4 -4Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
