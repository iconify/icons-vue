<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="j1b76grcg"/><path class="g6s2ijuaz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-return-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.g6s2ijuaz {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 8v8a4 4 0 0 0 4 4h2.127M20 11V8M4 8l1-2c.613-1.226 1.774-2 3-2h8c1.226 0 2.387.774 3 2l1 2M4 8h16m1 7v1a2 2 0 0 1-2 2h-5m3-3l-3 3l3 3");
}

.j1b76grcg {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M5 6c.568-1.133 1.7-1.998 3-2h8c1.3.002 2.432.867 3 2l1 2H4Z");
}

</style>
