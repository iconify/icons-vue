<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="k403_5ifs"/><path class="zjxi04ple"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-return-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.k403_5ifs {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M5 6c.339-.676 1.145-1.998 2-2h10c.855.002 1.661 1.324 2 2l1 2H4Z");
}

.zjxi04ple {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 8v10a2 2 0 0 0 2 2h4.127M20 11V8M4 8l1-2c.613-1.226 1.387-2 2-2h10c.613 0 1.387.774 2 2l1 2M4 8h16m1 7v1a2 2 0 0 1-2 2h-5m3-3l-3 3l3 3");
}

</style>
