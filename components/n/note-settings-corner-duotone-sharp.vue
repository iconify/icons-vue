<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="cxpzphlvi"/><path class="ud86jjhdm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-settings-corner-duotone-sharp" /></template>
<style>
.cxpzphlvi {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 9.537h-.987a4.006 4.006 0 0 0-5.236 1.083a1 1 0 0 1-.692.4a3.995 3.995 0 0 0-3.508 3.373l-.046 4.579V19c-.001.337.041.673.125 1H4V4h16Z");
}

.ft5dv1b6b {
  fill: none;
}

.ud86jjhdm {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.537 20H4V4h16v5.537M14 17a3 3 0 1 0 6 0a3 3 0 0 0-6 0m3-3v-1m2.598 2.5l.866-.5m-.866 3.5l.866.5M17 20v1m-2.598-2.5l-.866.5m.866-3.5l-.866-.5");
}

</style>
