<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="k_gp03zkl"/><path class="oq9hopbbt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-edit-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.k_gp03zkl {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m17 9l-.054.118l-.337.736l-.002.004c-.13.28-.341.515-.607.672a3.5 3.5 0 0 0-.831.636l-.026.027l-3.975 3.975A4 4 0 0 0 10 18v3H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h6l6 6Zm0-1l-4-4v2a2.003 2.003 0 0 0 2 2Zm-3 10l3.293-3.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L17 21h-3Z");
}

.oq9hopbbt {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h3m3-18l6 6m-6-6v4a2 2 0 0 0 2 2h4m-5 12v-3l3.293-3.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L17 21z");
}

</style>
