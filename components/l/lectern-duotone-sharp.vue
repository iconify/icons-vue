<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="u_vadtweb"/><path class="jk-cygbxt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lectern-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.jk-cygbxt {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 11h18l-2 4H5zm6 4v6m6-6v6m-9 0h12m-2-10V8l-3-3m-2-1a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

.u_vadtweb {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m21 11l-2 4h-4v6H9v-6H5l-2-4Z");
}

</style>
