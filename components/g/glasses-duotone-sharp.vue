<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="u2veh3b7m"/><path class="iiml8xp4i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:glasses-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.iiml8xp4i {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 15a4 4 0 1 0 8 0a4 4 0 0 0-8 0m10 0a4 4 0 1 0 8 0a4 4 0 0 0-8 0m-9.916-.817L5 5h3m12.916 9.183L19 5h-3m-5 10h2");
}

.u2veh3b7m {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 15a4 4 0 1 1 8 0a4 4 0 0 1-8 0m10 0a4 4 0 1 1 8 0a4 4 0 0 1-8 0");
}

</style>
